This is a list of sources that could help to improbe the performance:

- Do NOT use Reactivity System or Mutations for properties that will be updated frequently.

- Zooming in Workspace breaks the FPS when lots of Elements, especially images are displaced.

Prevent nested Data:
https://forum.vuejs.org/t/vuex-best-practices-for-complex-objects/10143

HTML Performance
http://www.stubbornella.org/content/2009/03/27/reflows-repaints-css-performance-making-your-javascript-slow/

Chrome Performance
https://www.html5rocks.com/en/tutorials/speed/layers/

`Another valuable feature that’s become available since we last worked on editor rendering is CSS containment declarations, which allows us to tell the browser that the contents of a particular element don’t affect the layout and painting of external elements. This leads to the browser performing work on smaller subtrees of the document when elements are updated.`

`In our rewrite, we used contain: strict on as many elements as possible, basically whenever we were able to assign an explicit height and width on an element. For example, we break the lines and line numbers into explicitly-sized tiles that contain six lines each, then apply strict containment to the tiles. This means that for a given edit, only a subset of the lines in the editor will be invalidated.`
https://blog.atom.io/2017/06/22/a-new-approach-to-text-rendering.html
