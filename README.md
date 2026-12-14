<!--
author:   André Dietrich

email:    LiaScript@web.de

version:  0.0.1

language: en

narrator: US English Female

edit:     true

comment:  Render draw.io (diagrams.net) diagrams from code blocks or URLs,
          edit their XML live, and develop them together in the
          draw.io editor within a LiaScript classroom.

script:   https://viewer.diagrams.net/js/viewer-static.min.js

attribute: [draw.io / diagrams.net](https://www.drawio.com)
           by [JGraph Ltd](https://www.jgraph.com) is licensed under
           [Apache-2.0](https://github.com/jgraph/drawio/blob/dev/LICENSE)

@onload
window.LiaDrawio = (function () {
  const EDITOR_ORIGIN = 'https://embed.diagrams.net'
  const EDITOR_URL = EDITOR_ORIGIN +
    '/?embed=1&proto=json&spin=1&saveAndExit=0&noSaveBtn=1&noExitBtn=1'
  const EMPTY_MODEL =
    '<mxGraphModel><root><mxCell id="0"/><mxCell id="1" parent="0"/></root></mxGraphModel>'

  const instances = {}

  const esc = (s) => String(s)
    .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;').replace(/\n/g, '&#10;').replace(/\r/g, '&#13;')
    .replace(/\t/g, '&#9;')

  const parse = (xml) => new DOMParser().parseFromString(xml, 'text/xml')

  // Returns null for a usable diagram, otherwise { message, line, column }.
  function check(xml) {
    xml = xml.trim()
    if (!xml) return { message: 'The diagram is empty.', line: 1, column: 1 }
    const doc = parse(xml)
    const error = doc.getElementsByTagName('parsererror')[0]
    if (error) {
      const text = error.textContent
      const pos = text.match(/line(?: number)?\s*(\d+)\D+?(\d+)/i)
      const detail = (text.match(/(?:error on line \d+ at column \d+:|XML Parsing Error:)\s*([^\n]+)/i) || [])[1]
      return {
        message: 'XML error: ' + (detail || text.split('\n')[0]).trim(),
        line: pos ? +pos[1] : 1,
        column: pos ? +pos[2] : 1,
      }
    }
    const root = doc.documentElement.nodeName
    if (root !== 'mxfile' && root !== 'mxGraphModel')
      return {
        message: 'Expected <mxfile> or <mxGraphModel> as root element, found <' + root + '>.',
        line: 1,
        column: 1,
      }
    return null
  }

  // Code block content is used as it is, anything else is treated as a URL.
  async function source(data) {
    data = data.trim()
    if (!data || data.startsWith('<')) return data
    const resp = await fetch(data)
    if (!resp.ok)
      throw new Error("Could not load '" + data + "' (" + resp.status + ' ' + resp.statusText + ')')
    return (await resp.text()).trim()
  }

  function view(container, xml) {
    const problem = check(xml)
    if (problem) throw new Error(problem.message + ' (line ' + problem.line + ')')
    container.innerHTML = ''
    const div = document.createElement('div')
    div.className = 'mxgraph'
    div.style.maxWidth = '100%'
    div.setAttribute('data-mxgraph', JSON.stringify({
      nav: true,
      resize: true,
      toolbar: 'pages zoom layers lightbox',
      xml: xml,
    }))
    container.appendChild(div)
    GraphViewer.createViewerForElement(div)
  }

  // <lia-drawio xml="…">: draws itself whenever LiaScript (re)creates it,
  // e.g. when the terminal output is rendered again.
  if (!customElements.get('lia-drawio'))
    customElements.define('lia-drawio', class extends HTMLElement {
      static get observedAttributes() { return ['xml'] }
      connectedCallback() { this.draw() }
      attributeChangedCallback() { if (this.isConnected) this.draw() }
      draw() {
        this.setAttribute('role', 'figure')
        this.setAttribute('aria-label', 'draw.io diagram')
        this.style.cssText = 'display: block; background: white; color: black; border-radius: 4px; max-width: 100%;'
        try { view(this, this.getAttribute('xml') || '') }
        catch (e) { this.textContent = e.message }
      }
    })

  const terminal = (xml, console) =>
    console.html('<lia-drawio xml="' + esc(xml) + '"></lia-drawio>')

  // --- collaborative editor ------------------------------------------------
  // A diagram is handled as pages -> cells. Every participant writes only the
  // cells they changed into their own classroom layer, as records
  // { p: page id, n: page name, c: cell id, x: cell XML or null, t: time }.
  // The shown diagram is the start diagram with the newest record per cell.

  function canon(el) {
    const attrs = [...el.attributes]
      .map((a) => [a.name, a.value])
      .sort((a, b) => (a[0] < b[0] ? -1 : a[0] > b[0] ? 1 : 0))
    const kids = [...el.children]
    return '<' + el.nodeName +
      attrs.map(([k, v]) => ' ' + k + '="' + esc(v) + '"').join('') +
      (kids.length ? '>' + kids.map(canon).join('') + '</' + el.nodeName + '>' : '/>')
  }

  async function decode(diagram) {
    const model = diagram.getElementsByTagName('mxGraphModel')[0]
    if (model) return model
    const text = diagram.textContent.trim()
    if (!text) return parse(EMPTY_MODEL).documentElement
    const bytes = Uint8Array.from(atob(text), (c) => c.charCodeAt(0))
    const stream = new Blob([bytes]).stream().pipeThrough(new DecompressionStream('deflate-raw'))
    return parse(decodeURIComponent(await new Response(stream).text())).documentElement
  }

  async function readPages(xml, prefix) {
    const problem = check(xml || EMPTY_MODEL)
    if (problem) throw new Error(problem.message + ' (line ' + problem.line + ')')
    const root = parse(xml || EMPTY_MODEL).documentElement
    const diagrams = root.nodeName === 'mxGraphModel'
      ? [{ id: prefix + '-0', name: 'Page-1', model: root }]
      : await Promise.all([...root.getElementsByTagName('diagram')].map(async (d, i) => ({
          id: d.getAttribute('id') || prefix + '-' + i,
          name: d.getAttribute('name') || 'Page-' + (i + 1),
          model: await decode(d),
        })))
    if (!diagrams.length)
      diagrams.push({ id: prefix + '-0', name: 'Page-1', model: parse(EMPTY_MODEL).documentElement })

    const pages = new Map()
    for (const d of diagrams) {
      const cells = new Map()
      const rootEl = d.model.getElementsByTagName('root')[0]
      for (const cell of rootEl ? rootEl.children : [])
        cells.set(cell.getAttribute('id'), canon(cell))
      pages.set(d.id, {
        id: d.id,
        name: d.name,
        attrs: [...d.model.attributes].map((a) => [a.name, a.value]),
        cells,
      })
    }
    return pages
  }

  const clone = (pages) =>
    new Map([...pages].map(([id, p]) => [id, { ...p, cells: new Map(p.cells) }]))

  function toXml(pages) {
    return '<mxfile host="LiaScript">' + [...pages.values()].map((p) =>
      '<diagram id="' + esc(p.id) + '" name="' + esc(p.name) + '"><mxGraphModel' +
      p.attrs.map(([k, v]) => ' ' + k + '="' + esc(v) + '"').join('') +
      '><root>' + [...p.cells.values()].join('') + '</root></mxGraphModel></diagram>'
    ).join('') + '</mxfile>'
  }

  function equal(a, b) {
    if (a.size !== b.size) return false
    for (const [id, p] of a) {
      const q = b.get(id)
      if (!q || q.cells.size !== p.cells.size) return false
      for (const [c, x] of p.cells) if (q.cells.get(c) !== x) return false
    }
    return true
  }

  function compose(base, layers) {
    const records = []
    for (const l of layers)
      for (const r of l.values) records.push({ r, owner: String(l.id) })
    records.sort((a, b) => a.r.t - b.r.t || (a.owner < b.owner ? -1 : a.owner > b.owner ? 1 : 0))

    const pages = clone(base)
    for (const { r } of records) {
      let page = pages.get(r.p)
      if (!page) {
        page = { id: r.p, name: r.n || r.p, attrs: [], cells: new Map() }
        pages.set(r.p, page)
      }
      if (r.x == null) page.cells.delete(r.c)
      else page.cells.set(r.c, r.x)
    }
    return pages
  }

  // Own changes: what differs from the editor's previous state and also from
  // the composed diagram last sent to it (so merged-in cells are not re-stamped).
  function diff(before, after, sent) {
    const t = Date.now()
    const changes = []
    const cell = (pages, pid, c) => { const p = pages.get(pid); return p ? p.cells.get(c) : undefined }
    for (const [pid, p] of after)
      for (const [c, x] of p.cells)
        if (cell(before, pid, c) !== x && cell(sent, pid, c) !== x)
          changes.push({ p: pid, n: p.name, c, x, t })
    for (const [pid, old] of before) {
      const p = after.get(pid)
      for (const c of old.cells.keys())
        if ((!p || !p.cells.has(c)) && cell(sent, pid, c) !== undefined)
          changes.push({ p: pid, n: old.name, c, x: null, t })
    }
    return changes
  }

  async function editor(uid, data) {
    if (instances[uid]) instances[uid]()

    const frame = document.getElementById('drawio-editor-' + uid)
    const output = document.getElementById('drawio-xml-' + uid)
    const status = document.getElementById('drawio-status-' + uid)
    document.getElementById('drawio-copy-' + uid).onclick =
      () => navigator.clipboard.writeText(output.value)

    const base = await readPages(await source(data), 'drawio-' + uid)
    const layer = LIA.classroom.layer('drawio:' + uid)

    let latest = clone(base) // start diagram plus every visible record
    let sent = latest        // last diagram sent to the editor
    let known = latest       // the editor's own state, from its last message
    let ready = false

    const post = (msg) =>
      frame.contentWindow && frame.contentWindow.postMessage(JSON.stringify(msg), EDITOR_ORIGIN)

    const load = () => {
      ready = false
      sent = known = latest
      output.value = toXml(sent)
      post({ action: 'load', xml: toXml(sent), autosave: 1 })
    }

    const apply = () => {
      if (!ready || equal(latest, sent)) return
      sent = latest
      if (equal(latest, known)) return
      post({ action: 'merge', xml: toXml(sent) })
    }

    const offLayer = layer.on((layers) => {
      latest = compose(base, layers)
      const others = layers.filter((l) => !l.me && l.values.length)
      status.textContent = others.length
        ? 'Also edited by: ' + others.map((l) => (l.symbol || '') + ' ' + (l.name || 'anonymous')).join(', ')
        : ''
      apply()
    })

    let queue = Promise.resolve()
    const receive = (evt) => {
      if (evt.source !== frame.contentWindow || evt.origin !== EDITOR_ORIGIN) return
      let msg
      try { msg = JSON.parse(evt.data) } catch (e) { return }
      switch (msg.event) {
        case 'init':
          load()
          break
        case 'load':
          queue = queue.then(async () => {
            if (msg.xml) known = await readPages(msg.xml, 'drawio-' + uid)
            ready = true
            apply()
          }).catch((e) => console.warn('drawio:', e))
          break
        case 'merge':
          if (msg.error) load()
          break
        case 'save':
        case 'autosave':
          if (!msg.xml) break
          output.value = msg.xml
          queue = queue.then(async () => {
            const current = await readPages(msg.xml, 'drawio-' + uid)
            const changes = diff(known, current, sent)
            known = current
            if (!changes.length) return
            const own = new Map(layer.get().map((r) => [r.p + '\n' + r.c, r]))
            for (const r of changes) own.set(r.p + '\n' + r.c, r)
            await layer.set([...own.values()])
          }).catch((e) => console.warn('drawio:', e))
          break
      }
    }

    window.addEventListener('message', receive)
    instances[uid] = () => {
      window.removeEventListener('message', receive)
      offLayer()
      delete instances[uid]
    }
    frame.src = EDITOR_URL
  }

  return { check, source, view, terminal, editor }
})()
@end


@drawio.render: @drawio.view_(@uid,```@0```)

@drawio.load: @drawio.view_(@uid,`@0`)

@drawio.view_
<div id="drawio-@0" role="figure" aria-label="draw.io diagram" style="background: white; color: black; border-radius: 4px; max-width: 100%;"></div>
<script modify="false">
LiaDrawio.source("@'1")
  .then((xml) => {
    LiaDrawio.view(document.getElementById('drawio-@0'), xml)
    send.lia("LIA: stop")
  })
  .catch((e) => {
    send.lia(String(e.message || e), [], false)
    send.lia("LIA: stop")
  })
"LIA: wait"
</script>
@end


@drawio.eval
<script>
const xml = "@'input"
const problem = LiaDrawio.check(xml)
if (problem) {
  const err = new LiaError(problem.message, 1)
  err.add_detail(0, problem.message, "error", problem.line - 1, problem.column - 1)
  throw err
}
LiaDrawio.terminal(xml, console)
"LIA: stop"
</script>
@end


@drawio.editor: @drawio.editor_(@uid,```@0```)

@drawio.editor_
<div style="height: 70vh; min-height: 450px; resize: vertical; overflow: hidden; border: 1px solid #888; border-radius: 4px;">
<iframe id="drawio-editor-@0" title="draw.io editor" style="width: 100%; height: 100%; border: 0;" allow="clipboard-read; clipboard-write"></iframe>
</div>
<div id="drawio-status-@0" aria-live="polite" style="font-size: 0.85em; opacity: 0.8;"></div>
<details>
<summary>Diagram XML</summary>
<button id="drawio-copy-@0" class="lia-btn lia-btn--outline" style="margin: 0.5em 0;">Copy XML</button>
<textarea id="drawio-xml-@0" readonly aria-label="XML of the diagram" style="width: 100%; min-height: 12em; font-family: monospace;"></textarea>
</details>
<script modify="false">
LiaDrawio.editor("@0", "@'1")
  .then(() => send.lia("LIA: stop"))
  .catch((e) => {
    send.lia(String(e.message || e), [], false)
    send.lia("LIA: stop")
  })
"LIA: wait"
</script>
@end
-->

# draw.io — Template

Render [draw.io / diagrams.net](https://www.drawio.com) diagrams from code
blocks or URLs, edit their XML live, and develop them together in the draw.io
editor within a LiaScript classroom.

Import this template via one of the following lines (pinned version / latest):

```markdown
import: https://raw.githubusercontent.com/LiaTemplates/drawio/0.0.1/README.md

import: https://raw.githubusercontent.com/LiaTemplates/drawio/master/README.md
```

| Macro                      | What it does                                                        |
| -------------------------- | ------------------------------------------------------------------- |
| `@drawio.render`           | renders the XML of a code block directly on the slide               |
| `@[drawio.load](url)`      | renders a `*.drawio` file from a URL                                |
| `@drawio.eval`             | editable XML code block, rendered into the terminal on every run    |
| `@drawio.editor`           | the draw.io editor, preloaded from a code block, collaborative      |

The macros accept the **uncompressed** draw.io XML (`<mxfile>` or
`<mxGraphModel>`). In draw.io you get it via *Extras → Edit Diagram* or by
saving with *File → Properties → Compressed* switched off. Compressed
diagrams from `*.drawio` files work as well.


## `@drawio.render`

Put the diagram XML into a code block and add the macro to its first line —
the code block itself is replaced by the diagram:

````markdown
```drawio @drawio.render
<mxGraphModel>
  ...
</mxGraphModel>
```
````

```drawio @drawio.render
<mxGraphModel>
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="start" value="Start" style="ellipse;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;" vertex="1" parent="1">
      <mxGeometry x="40" y="50" width="120" height="60" as="geometry" />
    </mxCell>
    <mxCell id="check" value="Does a template&lt;br&gt;already exist?" style="rhombus;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;" vertex="1" parent="1">
      <mxGeometry x="230" y="40" width="170" height="80" as="geometry" />
    </mxCell>
    <mxCell id="import" value="import: …" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
      <mxGeometry x="470" y="20" width="150" height="40" as="geometry" />
    </mxCell>
    <mxCell id="build" value="Build your own" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#b85450;" vertex="1" parent="1">
      <mxGeometry x="470" y="100" width="150" height="40" as="geometry" />
    </mxCell>
    <mxCell id="e1" style="edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;" edge="1" parent="1" source="start" target="check">
      <mxGeometry relative="1" as="geometry" />
    </mxCell>
    <mxCell id="e2" value="yes" style="edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;" edge="1" parent="1" source="check" target="import">
      <mxGeometry relative="1" as="geometry" />
    </mxCell>
    <mxCell id="e3" value="no" style="edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;" edge="1" parent="1" source="check" target="build">
      <mxGeometry relative="1" as="geometry" />
    </mxCell>
  </root>
</mxGraphModel>
```

The toolbar offers pages, zoom, layers and a fullscreen view.


## `@drawio.load`

Load a diagram from a URL with the link syntax — relative URLs are resolved
against the course, so a `*.drawio` file next to the `README.md` works:

```markdown
@[drawio.load](example.drawio)
```

@[drawio.load](example.drawio)


## `@drawio.eval`

Add `@drawio.eval` below a code block to make it editable: every run renders
the diagram into the terminal below. XML errors are marked at their line in
the editor. Try to change a label or a color and press run:

````markdown
```drawio
<mxGraphModel>
  ...
</mxGraphModel>
```
@drawio.eval
````

```drawio
<mxGraphModel>
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="a" value="Edit me" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
      <mxGeometry x="20" y="20" width="120" height="50" as="geometry" />
    </mxCell>
    <mxCell id="b" value="and run" style="ellipse;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;" vertex="1" parent="1">
      <mxGeometry x="220" y="20" width="120" height="50" as="geometry" />
    </mxCell>
    <mxCell id="ab" style="edgeStyle=orthogonalEdgeStyle;html=1;" edge="1" parent="1" source="a" target="b">
      <mxGeometry relative="1" as="geometry" />
    </mxCell>
  </root>
</mxGraphModel>
```
@drawio.eval


## `@drawio.editor`

The full draw.io editor, preloaded with the diagram from the code block (or,
with `@[drawio.editor](url)`, from a file). Without a code block, or with an
empty one, it starts with an empty canvas:

````markdown
```drawio @drawio.editor
<mxGraphModel>
  ...
</mxGraphModel>
```
````

```drawio @drawio.editor
<mxGraphModel>
  <root>
    <mxCell id="0" />
    <mxCell id="1" parent="0" />
    <mxCell id="idea" value="Idea" style="ellipse;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;" vertex="1" parent="1">
      <mxGeometry x="80" y="80" width="120" height="60" as="geometry" />
    </mxCell>
    <mxCell id="course" value="LiaScript course" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
      <mxGeometry x="300" y="90" width="160" height="40" as="geometry" />
    </mxCell>
    <mxCell id="arrow" style="edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;" edge="1" parent="1" source="idea" target="course">
      <mxGeometry relative="1" as="geometry" />
    </mxCell>
  </root>
</mxGraphModel>
```

**Working together:** In a LiaScript classroom in *Shared* mode, all
participants edit the same diagram — every change to a shape or connector
appears for the others. Different shapes can be changed at the same time; for
the same shape, the latest change wins. In *Summary* and *Details* mode every
participant works on an own copy and only the owner of the room sees the
combined diagram.

**Outside a classroom** the changes stay in your browser (they are stored
with the course from `version: 1.0.0` on). The current XML can be copied
from *Diagram XML* below the editor — for example to paste it back into the
course.


## Implementation

The template loads the diagrams.net viewer
(`viewer-static.min.js`) for `@drawio.render`, `@drawio.load` and
`@drawio.eval`, and embeds the editor from `embed.diagrams.net` via its JSON
`postMessage` protocol. All logic lives in `window.LiaDrawio`, defined in
`@onload`; the macros only call it:

```html
script:   https://viewer.diagrams.net/js/viewer-static.min.js

@drawio.render: @drawio.view_(@uid,```@0```)

@drawio.load: @drawio.view_(@uid,`@0`)

@drawio.view_
<div id="drawio-@0" role="figure" aria-label="draw.io diagram" ...></div>
<script modify="false">
LiaDrawio.source("@'1")
  .then((xml) => {
    LiaDrawio.view(document.getElementById('drawio-@0'), xml)
    send.lia("LIA: stop")
  })
  .catch((e) => {
    send.lia(String(e.message || e), [], false)
    send.lia("LIA: stop")
  })
"LIA: wait"
</script>
@end

@drawio.eval
<script>
const xml = "@'input"
const problem = LiaDrawio.check(xml)
if (problem) {
  const err = new LiaError(problem.message, 1)
  err.add_detail(0, problem.message, "error", problem.line - 1, problem.column - 1)
  throw err
}
LiaDrawio.terminal(xml, console)
"LIA: stop"
</script>
@end

@drawio.editor: @drawio.editor_(@uid,```@0```)

@drawio.editor_
<div ...><iframe id="drawio-editor-@0" title="draw.io editor" ...></iframe></div>
<div id="drawio-status-@0" aria-live="polite"></div>
<details> ... Copy XML button and textarea ... </details>
<script modify="false">
LiaDrawio.editor("@0", "@'1")
  ...
"LIA: wait"
</script>
@end
```

**Collaboration** uses one classroom layer per editor
(`LIA.classroom.layer('drawio:' + uid)`). Every participant stores only the
shapes and connectors they changed, each with a timestamp; deleted ones are
stored as `null`. The diagram everyone sees is the start diagram plus the
newest stored version of every cell, merged into the running editor with
draw.io's `merge` action, so selection and undo history are kept.

Limitations:

* The layer name contains the position of the editor (`@uid`): inserting a
  slide before it or another editor above it on the same slide starts a new,
  empty layer.
* Changes of the drawing order (*to front* / *to back*), page names and page
  settings (grid, background) are not shared; deleted pages stay as empty
  pages for the others.
