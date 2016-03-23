See http://stackoverflow.com/questions/27534263/making-ace-editor-resizable.

There is no out of box option for this, and css resizer does not work since it gets hidden behind scrollbar also editor can not detect when size of container dom node is changed.

However adding custom solution is very straightforward see https://github.com/ajaxorg/ace/blob/v1.1.8/lib/ace/ext/textarea.js#L248-L262 for a simple way of doing it or use jquery resizable like http://stackoverflow.com/a/24336105/1743328 suggests