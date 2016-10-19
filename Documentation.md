<p align="center">
  <img src="https://raw.github.com/inikulin/parse5/master/docs/logo.png" alt="parse5" />
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/parse5"><img alt="NPM Version" src="https://img.shields.io/npm/v/parse5.svg"></a>
</p>

<p align="center">
<i>WHATWG HTML5 specification-compliant, fast and ready for production HTML parsing/serialization toolset for Node.js</i>
</p>

# Table of contents

 * [Install](#install)
 * [Usage](#usage)
 * [API Reference](#api-reference)
 * [FAQ](#faq)
 * [Version history](#version-history)
 * [License](#license)

# Install
```
$ npm install parse5
```

# Usage
```js
var parse5 = require('parse5');

var document     = parse5.parse('<!DOCTYPE html><html><body>Hi there!</body></html>');
var documentHtml = parse5.serialize(document);


var fragment     = parse5.parseFragment('<td>Yo!</td>');
var fragmentHtml = parse5.serialize(fragment);
```
For more advanced examples, see [API reference](#api-reference) and [FAQ](#faq).

# API Reference
## Objects

<dl>
<dt><a href="#parse5">parse5</a> : <code>object</code></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#ElementLocationInfo">ElementLocationInfo</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#LocationInfo">LocationInfo</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#StartTagLocationInfo">StartTagLocationInfo</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#SAXParserOptions">SAXParserOptions</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#ParserOptions">ParserOptions</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#SerializerOptions">SerializerOptions</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#TreeAdapter">TreeAdapter</a> : <code>Object</code></dt>
<dd></dd>
</dl>

<a name="parse5"></a>

## parse5 : <code>object</code>
**Kind**: global namespace  

* [parse5](#parse5) : <code>object</code>
    * [.SAXParser](#parse5+SAXParser) ⇐ <code>stream.Transform</code>
        * [new SAXParser(options)](#new_parse5+SAXParser_new)
        * [.stop()](#parse5+SAXParser+stop)
        * ["startTag" (name, attrs, selfClosing, [location])](#parse5+SAXParser+event_startTag)
        * ["endTag" (name, [location])](#parse5+SAXParser+event_endTag)
        * ["comment" (text, [location])](#parse5+SAXParser+event_comment)
        * ["doctype" (name, publicId, systemId, [location])](#parse5+SAXParser+event_doctype)
        * ["text" (text, [location])](#parse5+SAXParser+event_text)
    * [.ParserStream](#parse5+ParserStream) ⇐ <code>stream.Writable</code>
        * [new ParserStream(options)](#new_parse5+ParserStream_new)
        * [.document](#parse5+ParserStream+document) : <code>ASTNode.&lt;document&gt;</code>
        * ["script" (scriptElement, documentWrite(html), resume)](#parse5+ParserStream+event_script)
    * [.SerializerStream](#parse5+SerializerStream) ⇐ <code>stream.Readable</code>
        * [new SerializerStream(node, [options])](#new_parse5+SerializerStream_new)
    * [.treeAdapters](#parse5+treeAdapters)
    * [.parse(html, [options])](#parse5+parse) ⇒ <code>ASTNode.&lt;Document&gt;</code>
    * [.parseFragment([fragmentContext], html, [options])](#parse5+parseFragment) ⇒ <code>ASTNode.&lt;DocumentFragment&gt;</code>
    * [.serialize(node, [options])](#parse5+serialize) ⇒ <code>String</code>

<a name="parse5+SAXParser"></a>

### parse5.SAXParser ⇐ <code>stream.Transform</code>
**Kind**: instance class of <code>[parse5](#parse5)</code>  
**Extends:** <code>stream.Transform</code>  

* [.SAXParser](#parse5+SAXParser) ⇐ <code>stream.Transform</code>
    * [new SAXParser(options)](#new_parse5+SAXParser_new)
    * [.stop()](#parse5+SAXParser+stop)
    * ["startTag" (name, attrs, selfClosing, [location])](#parse5+SAXParser+event_startTag)
    * ["endTag" (name, [location])](#parse5+SAXParser+event_endTag)
    * ["comment" (text, [location])](#parse5+SAXParser+event_comment)
    * ["doctype" (name, publicId, systemId, [location])](#parse5+SAXParser+event_doctype)
    * ["text" (text, [location])](#parse5+SAXParser+event_text)

<a name="new_parse5+SAXParser_new"></a>

#### new SAXParser(options)
Streaming [SAX](https://en.wikipedia.org/wiki/Simple_API_for_XML)-style HTML parser.
A [transform stream](https://nodejs.org/api/stream.html#stream_class_stream_transform)
(which means you can pipe *through* it, see example).


| Param | Type | Description |
| --- | --- | --- |
| options | <code>[SAXParserOptions](#SAXParserOptions)</code> | Parsing options. |

**Example**  
```js
var parse5 = require('parse5');
var http = require('http');
var fs = require('fs');

var file = fs.createWriteStream('/home/google.com.html');
var parser = new parse5.SAXParser();

parser.on('text', function(text) {
 // Handle page text content
 ...
});

http.get('http://google.com', function(res) {
 // SAXParser is the Transform stream, which means you can pipe
 // through it. So, you can analyze page content and, e.g., save it
 // to the file at the same time:
 res.pipe(parser).pipe(file);
});
```
<a name="parse5+SAXParser+stop"></a>

#### saxParser.stop()
Stops parsing. Useful if you want the parser to stop consuming CPU time once you've obtained the desired info
from the input stream. Doesn't prevent piping, so that data will flow through the parser as usual.

**Kind**: instance method of <code>[SAXParser](#parse5+SAXParser)</code>  
**Example**  
```js
var parse5 = require('parse5');
var http = require('http');
var fs = require('fs');

var file = fs.createWriteStream('/home/google.com.html');
var parser = new parse5.SAXParser();

parser.on('doctype', function(name, publicId, systemId) {
 // Process doctype info ans stop parsing
 ...
 parser.stop();
});

http.get('http://google.com', function(res) {
 // Despite the fact that parser.stop() was called whole
 // content of the page will be written to the file
 res.pipe(parser).pipe(file);
});
```
<a name="parse5+SAXParser+event_startTag"></a>

#### "startTag" (name, attrs, selfClosing, [location])
Raised when the parser encounters a start tag.

**Kind**: event emitted by <code>[SAXParser](#parse5+SAXParser)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Tag name. |
| attrs | <code>Array</code> | List of attributes in the `{ name: String, value: String, prefix?: String }` form. |
| selfClosing | <code>Boolean</code> | Indicates if the tag is self-closing. |
| [location] | <code>[StartTagLocationInfo](#StartTagLocationInfo)</code> | Start tag source code location info. Available if location info is enabled in [SAXParserOptions](#SAXParserOptions). |

<a name="parse5+SAXParser+event_endTag"></a>

#### "endTag" (name, [location])
Raised then parser encounters an end tag.

**Kind**: event emitted by <code>[SAXParser](#parse5+SAXParser)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Tag name. |
| [location] | <code>[LocationInfo](#LocationInfo)</code> | End tag source code location info. Available if location info is enabled in [SAXParserOptions](#SAXParserOptions). |

<a name="parse5+SAXParser+event_comment"></a>

#### "comment" (text, [location])
Raised then parser encounters a comment.

**Kind**: event emitted by <code>[SAXParser](#parse5+SAXParser)</code>  

| Param | Type | Description |
| --- | --- | --- |
| text | <code>String</code> | Comment text. |
| [location] | <code>[LocationInfo](#LocationInfo)</code> | Comment source code location info. Available if location info is enabled in [SAXParserOptions](#SAXParserOptions). |

<a name="parse5+SAXParser+event_doctype"></a>

#### "doctype" (name, publicId, systemId, [location])
Raised then parser encounters a [document type declaration](https://en.wikipedia.org/wiki/Document_type_declaration).

**Kind**: event emitted by <code>[SAXParser](#parse5+SAXParser)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Document type name. |
| publicId | <code>String</code> | Document type public identifier. |
| systemId | <code>String</code> | Document type system identifier. |
| [location] | <code>[LocationInfo](#LocationInfo)</code> | Document type declaration source code location info. Available if location info is enabled in [SAXParserOptions](#SAXParserOptions). |

<a name="parse5+SAXParser+event_text"></a>

#### "text" (text, [location])
Raised then parser encounters text content.

**Kind**: event emitted by <code>[SAXParser](#parse5+SAXParser)</code>  

| Param | Type | Description |
| --- | --- | --- |
| text | <code>String</code> | Text content. |
| [location] | <code>[LocationInfo](#LocationInfo)</code> | Text content code location info. Available if location info is enabled in [SAXParserOptions](#SAXParserOptions). |

<a name="parse5+ParserStream"></a>

### parse5.ParserStream ⇐ <code>stream.Writable</code>
**Kind**: instance class of <code>[parse5](#parse5)</code>  
**Extends:** <code>stream.Writable</code>  

* [.ParserStream](#parse5+ParserStream) ⇐ <code>stream.Writable</code>
    * [new ParserStream(options)](#new_parse5+ParserStream_new)
    * [.document](#parse5+ParserStream+document) : <code>ASTNode.&lt;document&gt;</code>
    * ["script" (scriptElement, documentWrite(html), resume)](#parse5+ParserStream+event_script)

<a name="new_parse5+ParserStream_new"></a>

#### new ParserStream(options)
Streaming HTML parser with scripting support.
A [writable stream](https://nodejs.org/api/stream.html#stream_class_stream_writable).


| Param | Type | Description |
| --- | --- | --- |
| options | <code>[ParserOptions](#ParserOptions)</code> | Parsing options. |

**Example**  
```js
var parse5 = require('parse5');
var http = require('http');

// Fetch the google.com content and obtain it's <body> node
http.get('http://google.com', function(res) {
 var parser = new parse5.ParserStream();

 parser.on('finish', function() {
     var body = parser.document.childNodes[0].childNodes[1];
 });

 res.pipe(parser);
});
```
<a name="parse5+ParserStream+document"></a>

#### parserStream.document : <code>ASTNode.&lt;document&gt;</code>
The resulting document node.

**Kind**: instance property of <code>[ParserStream](#parse5+ParserStream)</code>  
<a name="parse5+ParserStream+event_script"></a>

#### "script" (scriptElement, documentWrite(html), resume)
Raised then parser encounters a `<script>` element.
If this event has listeners, parsing will be suspended once it is emitted.
So, if `<script>` has the `src` attribute, you can fetch it, execute and then resume parsing just like browsers do.

**Kind**: event emitted by <code>[ParserStream](#parse5+ParserStream)</code>  

| Param | Type | Description |
| --- | --- | --- |
| scriptElement | <code>ASTNode</code> | The script element that caused the event. |
| documentWrite(html) | <code>function</code> | Write additional `html` at the current parsing position.  Suitable for implementing the DOM `document.write` and `document.writeln` methods. |
| resume | <code>function</code> | Resumes parsing. |

**Example**  
```js
var parse = require('parse5');
var http = require('http');

var parser = new parse5.ParserStream();

parser.on('script', function(scriptElement, documentWrite, resume) {
  var src = parse5.treeAdapters.default.getAttrList(scriptElement)[0].value;

  http.get(src, function(res) {
     // Fetch the script content, execute it with DOM built around `parser.document` and
     // `document.write` implemented using `documentWrite`.
     ...
     // Then resume parsing.
     resume();
  });
});

parser.end('<script src="example.com/script.js"></script>');
```
<a name="parse5+SerializerStream"></a>

### parse5.SerializerStream ⇐ <code>stream.Readable</code>
**Kind**: instance class of <code>[parse5](#parse5)</code>  
**Extends:** <code>stream.Readable</code>  
<a name="new_parse5+SerializerStream_new"></a>

#### new SerializerStream(node, [options])
Streaming AST node to an HTML serializer.
A [readable stream](https://nodejs.org/api/stream.html#stream_class_stream_readable).


| Param | Type | Description |
| --- | --- | --- |
| node | <code>ASTNode</code> | Node to serialize. |
| [options] | <code>[SerializerOptions](#SerializerOptions)</code> | Serialization options. |

**Example**  
```js
var parse5 = require('parse5');
var fs = require('fs');

var file = fs.createWriteStream('/home/index.html');

// Serializes the parsed document to HTML and writes it to the file.
var document = parse5.parse('<body>Who is John Galt?</body>');
var serializer = new parse5.SerializerStream(document);

serializer.pipe(file);
```
<a name="parse5+treeAdapters"></a>

### parse5.treeAdapters
Provides built-in tree adapters that can be used for parsing and serialization.

**Kind**: instance property of <code>[parse5](#parse5)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| default | <code>[TreeAdapter](#TreeAdapter)</code> | Default tree format for parse5. |
| htmlparser2 | <code>[TreeAdapter](#TreeAdapter)</code> | Quite popular [htmlparser2](https://github.com/fb55/htmlparser2) tree format (e.g. used by [cheerio](https://github.com/MatthewMueller/cheerio) and [jsdom](https://github.com/tmpvar/jsdom)). |

**Example**  
```js
var parse5 = require('parse5');

// Uses the default tree adapter for parsing.
var document = parse5.parse('<div></div>', { treeAdapter: parse5.treeAdapters.default });

// Uses the htmlparser2 tree adapter with the SerializerStream.
var serializer = new parse5.SerializerStream(node, { treeAdapter: parse5.treeAdapters.htmlparser2 });
```
<a name="parse5+parse"></a>

### parse5.parse(html, [options]) ⇒ <code>ASTNode.&lt;Document&gt;</code>
Parses an HTML string.

**Kind**: instance method of <code>[parse5](#parse5)</code>  
**Returns**: <code>ASTNode.&lt;Document&gt;</code> - document  

| Param | Type | Description |
| --- | --- | --- |
| html | <code>string</code> | Input HTML string. |
| [options] | <code>[ParserOptions](#ParserOptions)</code> | Parsing options. |

**Example**  
```js
var parse5 = require('parse5');

var document = parse5.parse('<!DOCTYPE html><html><head></head><body>Hi there!</body></html>');
```
<a name="parse5+parseFragment"></a>

### parse5.parseFragment([fragmentContext], html, [options]) ⇒ <code>ASTNode.&lt;DocumentFragment&gt;</code>
Parses an HTML fragment.

**Kind**: instance method of <code>[parse5](#parse5)</code>  
**Returns**: <code>ASTNode.&lt;DocumentFragment&gt;</code> - documentFragment  

| Param | Type | Description |
| --- | --- | --- |
| [fragmentContext] | <code>ASTNode</code> | Parsing context element. If specified, given fragment will be parsed as if it was set to the context element's `innerHTML` property. |
| html | <code>string</code> | Input HTML fragment string. |
| [options] | <code>[ParserOptions](#ParserOptions)</code> | Parsing options. |

**Example**  
```js
var parse5 = require('parse5');

var documentFragment = parse5.parseFragment('<table></table>');

// Parses the html fragment in the context of the parsed <table> element.
var trFragment = parser.parseFragment(documentFragment.childNodes[0], '<tr><td>Shake it, baby</td></tr>');
```
<a name="parse5+serialize"></a>

### parse5.serialize(node, [options]) ⇒ <code>String</code>
Serializes an AST node to an HTML string.

**Kind**: instance method of <code>[parse5](#parse5)</code>  
**Returns**: <code>String</code> - html  

| Param | Type | Description |
| --- | --- | --- |
| node | <code>ASTNode</code> | Node to serialize. |
| [options] | <code>[SerializerOptions](#SerializerOptions)</code> | Serialization options. |

**Example**  
```js
var parse5 = require('parse5');

var document = parse5.parse('<!DOCTYPE html><html><head></head><body>Hi there!</body></html>');

// Serializes a document.
var html = parse5.serialize(document);

// Serializes the <body> element content.
var bodyInnerHtml = parse5.serialize(document.childNodes[0].childNodes[1]);
```
<a name="ElementLocationInfo"></a>

## ElementLocationInfo : <code>Object</code>
**Kind**: global typedef  
**Extends:** <code>[StartTagLocationInfo](#StartTagLocationInfo)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| startTag | <code>[StartTagLocationInfo](#StartTagLocationInfo)</code> | Element's start tag location info. |
| endTag | <code>[LocationInfo](#LocationInfo)</code> | Element's end tag location info. |

<a name="LocationInfo"></a>

## LocationInfo : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| line | <code>Number</code> | One-based line index |
| col | <code>Number</code> | One-based column index |
| startOffset | <code>Number</code> | Zero-based first character index |
| endOffset | <code>Number</code> | Zero-based last character index |

<a name="StartTagLocationInfo"></a>

## StartTagLocationInfo : <code>Object</code>
**Kind**: global typedef  
**Extends:** <code>[LocationInfo](#LocationInfo)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| attrs | <code>Dictionary.&lt;String, LocationInfo&gt;</code> | Start tag attributes' location info. |

<a name="SAXParserOptions"></a>

## SAXParserOptions : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| locationInfo | <code>Boolean</code> | <code>false</code> | Enables source code location information for the tokens. When enabled, each token event handler will receive [LocationInfo](#LocationInfo) (or [StartTagLocationInfo](#StartTagLocationInfo)) object as its last argument. |

<a name="ParserOptions"></a>

## ParserOptions : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| locationInfo | <code>Boolean</code> | <code>false</code> | Enables source code location information for the nodes. When enabled, each node (except root node) has the `__location` property. In case the node is not an empty element, `__location` will be [ElementLocationInfo](#ElementLocationInfo) object, otherwise it's [LocationInfo](#LocationInfo). If the element was implicitly created by the parser it's `__location` property will be `null`. |
| treeAdapter | <code>[TreeAdapter](#TreeAdapter)</code> | <code>parse5.treeAdapters.default</code> | Specifies the resulting tree format. |

<a name="SerializerOptions"></a>

## SerializerOptions : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| treeAdapter | <code>[TreeAdapter](#TreeAdapter)</code> | <code>parse5.treeAdapters.default</code> | Specifies input tree format. |

<a name="TreeAdapter"></a>

## TreeAdapter : <code>Object</code>
**Kind**: global typedef  

* [TreeAdapter](#TreeAdapter) : <code>Object</code>
    * [.createDocument()](#TreeAdapter.createDocument) ⇒ <code>ASTNode.&lt;Document&gt;</code>
    * [.createDocumentFragment()](#TreeAdapter.createDocumentFragment) ⇒ <code>ASTNode.&lt;DocumentFragment&gt;</code>
    * [.createElement(tagName, namespaceURI, attrs)](#TreeAdapter.createElement) ⇒ <code>ASTNode.&lt;Element&gt;</code>
    * [.createCommentNode(data)](#TreeAdapter.createCommentNode) ⇒ <code>ASTNode.&lt;CommentNode&gt;</code>
    * [.appendChild(parentNode, newNode)](#TreeAdapter.appendChild)
    * [.insertBefore(parentNode, newNode, referenceNode)](#TreeAdapter.insertBefore)
    * [.setTemplateContent(templateElement, contentTemplate)](#TreeAdapter.setTemplateContent)
    * [.getTemplateContent(templateElement)](#TreeAdapter.getTemplateContent) ⇒ <code>ASTNode.&lt;DocumentFragment&gt;</code>
    * [.setDocumentType(document, name, publicId, systemId)](#TreeAdapter.setDocumentType)
    * [.setQuirksMode(document)](#TreeAdapter.setQuirksMode)
    * [.isQuirksMode(document)](#TreeAdapter.isQuirksMode) ⇒ <code>Boolean</code>
    * [.detachNode(node)](#TreeAdapter.detachNode)
    * [.insertText(parentNode, text)](#TreeAdapter.insertText)
    * [.insertTextBefore(parentNode, text, referenceNode)](#TreeAdapter.insertTextBefore)
    * [.adoptAttributes(recipientNode, attrs)](#TreeAdapter.adoptAttributes)
    * [.getFirstChild(node)](#TreeAdapter.getFirstChild) ⇒ <code>ASTNode</code>
    * [.getChildNodes(node)](#TreeAdapter.getChildNodes) ⇒ <code>Array</code>
    * [.getParentNode(node)](#TreeAdapter.getParentNode) ⇒ <code>ASTNode</code>
    * [.getAttrList(node)](#TreeAdapter.getAttrList) ⇒ <code>Array</code>
    * [.getTagName(element)](#TreeAdapter.getTagName) ⇒ <code>String</code>
    * [.getNamespaceURI(element)](#TreeAdapter.getNamespaceURI) ⇒ <code>String</code>
    * [.getTextNodeContent(textNode)](#TreeAdapter.getTextNodeContent) ⇒ <code>String</code>
    * [.getCommentNodeContent(commentNode)](#TreeAdapter.getCommentNodeContent) ⇒ <code>String</code>
    * [.getDocumentTypeNodeName(doctypeNode)](#TreeAdapter.getDocumentTypeNodeName) ⇒ <code>String</code>
    * [.getDocumentTypeNodePublicId(doctypeNode)](#TreeAdapter.getDocumentTypeNodePublicId) ⇒ <code>String</code>
    * [.getDocumentTypeNodeSystemId(doctypeNode)](#TreeAdapter.getDocumentTypeNodeSystemId) ⇒ <code>String</code>
    * [.isTextNode(node)](#TreeAdapter.isTextNode) ⇒ <code>Boolean</code>
    * [.isCommentNode(node)](#TreeAdapter.isCommentNode) ⇒ <code>Boolean</code>
    * [.isDocumentTypeNode(node)](#TreeAdapter.isDocumentTypeNode) ⇒ <code>Boolean</code>
    * [.isElementNode(node)](#TreeAdapter.isElementNode) ⇒ <code>Boolean</code>

<a name="TreeAdapter.createDocument"></a>

### TreeAdapter.createDocument() ⇒ <code>ASTNode.&lt;Document&gt;</code>
Creates a document node.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>ASTNode.&lt;Document&gt;</code> - document  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L19)  
<a name="TreeAdapter.createDocumentFragment"></a>

### TreeAdapter.createDocumentFragment() ⇒ <code>ASTNode.&lt;DocumentFragment&gt;</code>
Creates a document fragment node.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>ASTNode.&lt;DocumentFragment&gt;</code> - fragment  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L37)  
<a name="TreeAdapter.createElement"></a>

### TreeAdapter.createElement(tagName, namespaceURI, attrs) ⇒ <code>ASTNode.&lt;Element&gt;</code>
Creates an element node.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>ASTNode.&lt;Element&gt;</code> - element  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L61)  

| Param | Type | Description |
| --- | --- | --- |
| tagName | <code>String</code> | Tag name of the element. |
| namespaceURI | <code>String</code> | Namespace of the element. |
| attrs | <code>Array</code> | Attribute name-value pair array.                         Foreign attributes may contain `namespace` and `prefix` fields as well. |

<a name="TreeAdapter.createCommentNode"></a>

### TreeAdapter.createCommentNode(data) ⇒ <code>ASTNode.&lt;CommentNode&gt;</code>
Creates a comment node.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>ASTNode.&lt;CommentNode&gt;</code> - comment  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L85)  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>String</code> | Comment text. |

<a name="TreeAdapter.appendChild"></a>

### TreeAdapter.appendChild(parentNode, newNode)
Appends a child node to the given parent node.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L114)  

| Param | Type | Description |
| --- | --- | --- |
| parentNode | <code>ASTNode</code> | Parent node. |
| newNode | <code>ASTNode</code> | Child node. |

<a name="TreeAdapter.insertBefore"></a>

### TreeAdapter.insertBefore(parentNode, newNode, referenceNode)
Inserts a child node to the given parent node before the given reference node.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L131)  

| Param | Type | Description |
| --- | --- | --- |
| parentNode | <code>ASTNode</code> | Parent node. |
| newNode | <code>ASTNode</code> | Child node. |
| referenceNode | <code>ASTNode</code> | Reference node. |

<a name="TreeAdapter.setTemplateContent"></a>

### TreeAdapter.setTemplateContent(templateElement, contentTemplate)
Sets the `<template>` element content element.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L149)  

| Param | Type | Description |
| --- | --- | --- |
| templateElement | <code>ASTNode.&lt;TemplateElement&gt;</code> | `<template>` element. |
| contentTemplate | <code>ASTNode.&lt;DocumentFragment&gt;</code> | Content element. |

<a name="TreeAdapter.getTemplateContent"></a>

### TreeAdapter.getTemplateContent(templateElement) ⇒ <code>ASTNode.&lt;DocumentFragment&gt;</code>
Returns the `<template>` element content element.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L166)  

| Param | Type | Description |
| --- | --- | --- |
| templateElement | <code>ASTNode.&lt;TemplateElement&gt;</code> | `<template>` element. |

<a name="TreeAdapter.setDocumentType"></a>

### TreeAdapter.setDocumentType(document, name, publicId, systemId)
Sets the document type. If the `document` already contains a document type node, the `name`, `publicId` and `systemId`
properties of this node will be updated with the provided values. Otherwise, creates a new document type node
with the given properties and inserts it into the `document`.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L185)  

| Param | Type | Description |
| --- | --- | --- |
| document | <code>ASTNode.&lt;Document&gt;</code> | Document node. |
| name | <code>String</code> | Document type name. |
| publicId | <code>String</code> | Document type public identifier. |
| systemId | <code>String</code> | Document type system identifier. |

<a name="TreeAdapter.setQuirksMode"></a>

### TreeAdapter.setQuirksMode(document)
Sets the document's quirks mode flag.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L221)  

| Param | Type | Description |
| --- | --- | --- |
| document | <code>ASTNode.&lt;Document&gt;</code> | Document node. |

<a name="TreeAdapter.isQuirksMode"></a>

### TreeAdapter.isQuirksMode(document) ⇒ <code>Boolean</code>
Determines if the document's quirks mode flag is set.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L237)  

| Param | Type | Description |
| --- | --- | --- |
| document | <code>ASTNode.&lt;Document&gt;</code> | Document node. |

<a name="TreeAdapter.detachNode"></a>

### TreeAdapter.detachNode(node)
Removes a node from its parent.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L251)  

| Param | Type | Description |
| --- | --- | --- |
| node | <code>ASTNode</code> | Node. |

<a name="TreeAdapter.insertText"></a>

### TreeAdapter.insertText(parentNode, text)
Inserts text into a node. If the last child of the node is a text node, the provided text will be appended to the
text node content. Otherwise, inserts a new text node with the given text.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L273)  

| Param | Type | Description |
| --- | --- | --- |
| parentNode | <code>ASTNode</code> | Node to insert text into. |
| text | <code>String</code> | Text to insert. |

<a name="TreeAdapter.insertTextBefore"></a>

### TreeAdapter.insertTextBefore(parentNode, text, referenceNode)
Inserts text into a sibling node that goes before the reference node. If this sibling node is the text node,
the provided text will be appended to the text node content. Otherwise, inserts a new sibling text node with
the given text before the reference node.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L301)  

| Param | Type | Description |
| --- | --- | --- |
| parentNode | <code>ASTNode</code> | Node to insert text into. |
| text | <code>String</code> | Text to insert. |
| referenceNode | <code>ASTNode</code> | Node to insert text before. |

<a name="TreeAdapter.adoptAttributes"></a>

### TreeAdapter.adoptAttributes(recipientNode, attrs)
Copies attributes to the given node. Only attributes that are not yet present in the node are copied.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L321)  

| Param | Type | Description |
| --- | --- | --- |
| recipientNode | <code>ASTNode</code> | Node to copy attributes into. |
| attrs | <code>Array</code> | Attributes to copy. |

<a name="TreeAdapter.getFirstChild"></a>

### TreeAdapter.getFirstChild(node) ⇒ <code>ASTNode</code>
Returns the first child of the given node.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>ASTNode</code> - firstChild  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L348)  

| Param | Type | Description |
| --- | --- | --- |
| node | <code>ASTNode</code> | Node. |

<a name="TreeAdapter.getChildNodes"></a>

### TreeAdapter.getChildNodes(node) ⇒ <code>Array</code>
Returns the given node's children in an array.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>Array</code> - children  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L364)  

| Param | Type | Description |
| --- | --- | --- |
| node | <code>ASTNode</code> | Node. |

<a name="TreeAdapter.getParentNode"></a>

### TreeAdapter.getParentNode(node) ⇒ <code>ASTNode</code>
Returns the given node's parent.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>ASTNode</code> - parent  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L380)  

| Param | Type | Description |
| --- | --- | --- |
| node | <code>ASTNode</code> | Node. |

<a name="TreeAdapter.getAttrList"></a>

### TreeAdapter.getAttrList(node) ⇒ <code>Array</code>
Returns the given node's attributes in an array, in the form of name-value pairs.
Foreign attributes may contain `namespace` and `prefix` fields as well.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>Array</code> - attributes  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L397)  

| Param | Type | Description |
| --- | --- | --- |
| node | <code>ASTNode</code> | Node. |

<a name="TreeAdapter.getTagName"></a>

### TreeAdapter.getTagName(element) ⇒ <code>String</code>
Returns the given element's tag name.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>String</code> - tagName  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L415)  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>ASTNode.&lt;Element&gt;</code> | Element. |

<a name="TreeAdapter.getNamespaceURI"></a>

### TreeAdapter.getNamespaceURI(element) ⇒ <code>String</code>
Returns the given element's namespace.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>String</code> - namespaceURI  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L431)  

| Param | Type | Description |
| --- | --- | --- |
| element | <code>ASTNode.&lt;Element&gt;</code> | Element. |

<a name="TreeAdapter.getTextNodeContent"></a>

### TreeAdapter.getTextNodeContent(textNode) ⇒ <code>String</code>
Returns the given text node's content.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>String</code> - text  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L447)  

| Param | Type | Description |
| --- | --- | --- |
| textNode | <code>ASTNode.&lt;Text&gt;</code> | Text node. |

<a name="TreeAdapter.getCommentNodeContent"></a>

### TreeAdapter.getCommentNodeContent(commentNode) ⇒ <code>String</code>
Returns the given comment node's content.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>String</code> - commentText  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L463)  

| Param | Type | Description |
| --- | --- | --- |
| commentNode | <code>ASTNode.&lt;Comment&gt;</code> | Comment node. |

<a name="TreeAdapter.getDocumentTypeNodeName"></a>

### TreeAdapter.getDocumentTypeNodeName(doctypeNode) ⇒ <code>String</code>
Returns the given document type node's name.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>String</code> - name  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L479)  

| Param | Type | Description |
| --- | --- | --- |
| doctypeNode | <code>ASTNode.&lt;DocumentType&gt;</code> | Document type node. |

<a name="TreeAdapter.getDocumentTypeNodePublicId"></a>

### TreeAdapter.getDocumentTypeNodePublicId(doctypeNode) ⇒ <code>String</code>
Returns the given document type node's public identifier.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>String</code> - publicId  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L495)  

| Param | Type | Description |
| --- | --- | --- |
| doctypeNode | <code>ASTNode.&lt;DocumentType&gt;</code> | Document type node. |

<a name="TreeAdapter.getDocumentTypeNodeSystemId"></a>

### TreeAdapter.getDocumentTypeNodeSystemId(doctypeNode) ⇒ <code>String</code>
Returns the given document type node's system identifier.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**Returns**: <code>String</code> - systemId  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L511)  

| Param | Type | Description |
| --- | --- | --- |
| doctypeNode | <code>ASTNode.&lt;DocumentType&gt;</code> | Document type node. |

<a name="TreeAdapter.isTextNode"></a>

### TreeAdapter.isTextNode(node) ⇒ <code>Boolean</code>
Determines if the given node is a text node.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L526)  

| Param | Type | Description |
| --- | --- | --- |
| node | <code>ASTNode</code> | Node. |

<a name="TreeAdapter.isCommentNode"></a>

### TreeAdapter.isCommentNode(node) ⇒ <code>Boolean</code>
Determines if the given node is a comment node.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L544)  

| Param | Type | Description |
| --- | --- | --- |
| node | <code>ASTNode</code> | Node. |

<a name="TreeAdapter.isDocumentTypeNode"></a>

### TreeAdapter.isDocumentTypeNode(node) ⇒ <code>Boolean</code>
Determines if the given node is a document type node.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L560)  

| Param | Type | Description |
| --- | --- | --- |
| node | <code>ASTNode</code> | Node. |

<a name="TreeAdapter.isElementNode"></a>

### TreeAdapter.isElementNode(node) ⇒ <code>Boolean</code>
Determines if the given node is an element.

**Kind**: static method of <code>[TreeAdapter](#TreeAdapter)</code>  
**See**: [default implementation.](https://github.com/inikulin/parse5/blob/tree-adapter-docs-rev/lib/tree_adapters/default.js#L576)  

| Param | Type | Description |
| --- | --- | --- |
| node | <code>ASTNode</code> | Node. |


# FAQ

## Q: I want to work with my own document tree format. How can I do this?

You can create a custom tree adapter, so that parse5 can work with your own DOM-tree implementation.
Then pass it to the parser or serializer via the `treeAdapter` option:

```js
var parse5 = require('parse5');

var myTreeAdapter = {
   //Adapter methods...
};

var document = parse5.parse('<div></div>', { treeAdapter: myTreeAdapter });

var html = parse5.serialize(document, { treeAdapter: myTreeAdapter });
```
Refer to the [API reference](#TreeAdapter) for the description of methods that should be exposed by the tree adapter, as well as links to their
default implementation.

## Q: How can I use parse5 in the browser?

Compile it with [browserify](http://browserify.org/) and you're set.

## Q: I'm parsing `<img src="foo">` with the `SAXParser` and I expect the `selfClosing` flag to be `true` for the `<img>` tag. But it's not. Is there something wrong with the parser?

No. A self-closing tag is a tag that has a `/` before the closing bracket. E.g: `<br/>`, `<meta/>`.
In the provided example, the tag simply doesn't have an end tag. Self-closing tags and tags without end tags are treated differently by the
parser: in case of a self-closing tag, the parser does not look up for the corresponding closing tag and expects the element not to have any content.
But if a start tag is not self-closing, the parser treats everything that follows it (with a few exceptions) as the element content.
However, if the start tag is in the list of [void elements](https://html.spec.whatwg.org/multipage/syntax.html#void-elements), the parser expects the corresponding
element not to have content and behaves in the same way as if the element was self-closing. So, semantically, if an element is
void, self-closing tags and tags without closing tags are equivalent, but it's not true for other tags.

**TL;DR**: `selfClosing` is a part of lexical information and is set only if the tag has `/` before the closing bracket in the source code.

## Q: I have some weird output from the parser, seems like a bug.

Most likely, it's not. There are a lot of weird edge cases in HTML5 parsing algorithm, e.g.:
```html
<b>1<p>2</b>3</p>
```

will be parsed as

```html
<b>1</b><p><b>2</b>3</p>
```

Just try it in the latest version of your browser before submitting an issue.


# Version history

# 2.2.3
 * Fixed: Fixed incorrect LocationInfo.endOffset for non-implicitly closed elements (refix for GH [#109](https://github.com/inikulin/parse5/issues/109)) (by [@wooorm](https://github.com/wooorm)).

## 2.2.2
 * Fixed: Incorrect location info for text in SAXParser (GH [#153](https://github.com/inikulin/parse5/issues/153)).
 * Fixed: Incorrect `LocationInfo.endOffset` for implicitly closed `<p>` element (GH [#109](https://github.com/inikulin/parse5/issues/109)).
 * Fixed: Infinite input data buffering in streaming parsers. Now parsers try to not buffer more than 64K of input data.
 However, there are still some edge cases left that will lead to significant memory consumption, but they are quite exotic
 and extremely rare in the wild (GH [#102](https://github.com/inikulin/parse5/issues/102), GH [#130](https://github.com/inikulin/parse5/issues/130));


## 2.2.1
 * Fixed: SAXParser HTML integration point handling for adjustable SVG tags.
 * Fixed: SAXParser now adjust SVG tag names for end tags.
 * Fixed: Location info line calculation on tokenizer character unconsumption (by [@ChadKillingsworth](https://github.com/ChadKillingsworth)).

## 2.2.0
* SAXParser (by [@RReverser](https://github.com/RReverser))
 * Fixed: Handling of `\n` in `<pre>`, `<textarea>` and `<listing>`.
 * Fixed: Tag names and attribute names adjustment in foreign content (GH [#99](https://github.com/inikulin/parse5/issues/99)).
 * Fixed: Handling of `<image>`.

* Latest spec changes
 * Updated: `<isindex>` now don't have special handling (GH [#122](https://github.com/inikulin/parse5/issues/122)).
 * Updated: Adoption agency algorithm now preserves lexical order of text nodes (GH [#129](https://github.com/inikulin/parse5/issues/129)).
 * Updated: `<menuitem>` now behaves like `<option>`.

* Fixed: Element nesting corrections now take namespaces into consideration.

## 2.1.5
 * Fixed: ParserStream accidentally hangs up on scripts (GH [#101](https://github.com/inikulin/parse5/issues/101)).

## 2.1.4
 * Fixed: Keep ParserStream sync for the inline scripts (GH [#98](https://github.com/inikulin/parse5/issues/98) follow up).

## 2.1.3
 * Fixed: Synchronously calling resume() leads to crash (GH [#98](https://github.com/inikulin/parse5/issues/98)).

## 2.1.2
 * Fixed: SAX parser silently exits on big files (GH [#97](https://github.com/inikulin/parse5/issues/97)).

## 2.1.1
 * Fixed: location info not attached for empty attributes (GH [#96](https://github.com/inikulin/parse5/issues/96))
 (by [@yyx990803](https://github.com/yyx990803)).

## 2.1.0
 * Added: location info for attributes (GH [#43](https://github.com/inikulin/parse5/issues/43)) (by [@sakagg](https://github.com/sakagg)
  and [@yyx990803](https://github.com/yyx990803)).
 * Fixed: `parseFragment` with `locationInfo` regression when parsing `<template>`(GH [#90](https://github.com/inikulin/parse5/issues/90))
  (by [@yyx990803](https://github.com/yyx990803)).

## 2.0.2
 * Fixed: yet another case of incorrect `parseFragment` arguments fallback (GH [#84](https://github.com/inikulin/parse5/issues/84)).

## 2.0.1
 * Fixed: `parseFragment` arguments processing (GH [#82](https://github.com/inikulin/parse5/issues/82)).

## 2.0.0
 * Added: [ParserStream](https://github.com/inikulin/parse5/wiki/Documentation#parse5+ParserStream) with the scripting support. (GH [#26](https://github.com/inikulin/parse5/issues/26)).
 * Added: [SerializerStream](https://github.com/inikulin/parse5/wiki/Documentation#parse5+SerializerStream). (GH [#26](https://github.com/inikulin/parse5/issues/26)).
 * Added: Line/column location info. (GH [#67](https://github.com/inikulin/parse5/issues/67)).
 * Update (**breaking**): Location info properties `start` and `end` were renamed to `startOffset` and `endOffset` respectively.
 * Update (**breaking**): `SimpleApiParser` was renamed to [SAXParser](https://github.com/inikulin/parse5/wiki/Documentation#parse5+SAXParser).
 * Update (**breaking**): [SAXParser](https://github.com/inikulin/parse5/wiki/Documentation#parse5+SAXParser) is the [transform stream](https://nodejs.org/api/stream.html#stream_class_stream_transform)
   now. (GH [#26](https://github.com/inikulin/parse5/issues/26)).
 * Update (**breaking**): [SAXParser](https://github.com/inikulin/parse5/wiki/Documentation#parse5+SAXParser) handler subscription is done via events now.
 * Added: [SAXParser.stop()](https://github.com/inikulin/parse5/wiki/Documentation#parse5+SAXParser+stop). (GH [#47](https://github.com/inikulin/parse5/issues/47)).
 * Add (**breaking**): [parse5.parse()](https://github.com/inikulin/parse5/wiki/Documentation#parse5+parse) and [parse5.parseFragment()](https://github.com/inikulin/parse5/wiki/Documentation#parse5+parseFragment)
   methods as replacement for the `Parser` class.
 * Add (**breaking**): [parse5.serialize()](https://github.com/inikulin/parse5/wiki/Documentation#parse5+serialized) method as replacement for the `Serializer` class.
 * Updated: parsing algorithm was updated with the latest [HTML spec](https://html.spec.whatwg.org/) changes.
 * Removed (**breaking**): `decodeHtmlEntities` and `encodeHtmlEntities` options. (GH [#75](https://github.com/inikulin/parse5/issues/75)).
 * Add (**breaking**): [TreeAdapter.setTemplateContent()](https://github.com/inikulin/parse5/wiki/Documentation#TreeAdapter.setTemplateContent) and [TreeAdapter.getTemplateContent()](https://github.com/inikulin/parse5/wiki/Documentation#TreeAdapter.getTemplateContent) methods. (GH [#78](https://github.com/inikulin/parse5/issues/78)).
 * Update (**breaking**): `default` tree adapter now stores `<template>` content in `template.content` property instead of `template.childNodes[0]`.

## 1.5.1
 * Fixed: Qualified tag name emission in Serializer (GH [#79](https://github.com/inikulin/parse5/issues/79)).

## 1.5.0
 * Added: Location info for the element start and end tags (by [@sakagg](https://github.com/sakagg)).

## 1.4.2
 * Fixed: htmlparser2 tree adapter `DocumentType.data` property rendering (GH [#45](https://github.com/inikulin/parse5/issues/45)).

## 1.4.1
 * Fixed: Location info handling for the implicitly generated `<html>` and `<body>` elements (GH [#44](https://github.com/inikulin/parse5/issues/44)).

## 1.4.0
 * Added: Parser [decodeHtmlEntities](https://github.com/inikulin/parse5#optionsdecodehtmlentities) option.
 * Added: SimpleApiParser [decodeHtmlEntities](https://github.com/inikulin/parse5#optionsdecodehtmlentities-1) option.
 * Added: Parser [locationInfo](https://github.com/inikulin/parse5#optionslocationinfo) option.
 * Added: SimpleApiParser [locationInfo](https://github.com/inikulin/parse5#optionslocationinfo-1) option.

## 1.3.2
 * Fixed: `<form>` processing in `<template>` (GH [#40](https://github.com/inikulin/parse5/issues/40)).

## 1.3.1
 * Fixed: text node in `<template>` serialization problem with custom tree adapter (GH [#38](https://github.com/inikulin/parse5/issues/38)).

## 1.3.0
 * Added: Serializer `encodeHtmlEntities` option.

## 1.2.0
 * Added: `<template>` support
 * `parseFragment` now uses `<template>` as default `contextElement`. This leads to the more "forgiving" parsing manner.
 * `TreeSerializer` was renamed to `Serializer`. However, serializer is accessible as `parse5.TreeSerializer` for backward compatibility .

## 1.1.6
 * Fixed: apply latest changes to the `htmlparser2` tree format (DOM Level1 node emulation).

## 1.1.5
 * Added: [jsdom](https://github.com/tmpvar/jsdom)-specific parser with scripting support. Undocumented for `jsdom` internal use only.

## 1.1.4
 * Added: logo
 * Fixed: use fake `document` element for fragment parsing (required by [jsdom](https://github.com/tmpvar/jsdom)).

## 1.1.3
 * Development files (e.g. `.travis.yml`, `.editorconfig`) are removed from NPM package.

## 1.1.2
 * Fixed: crash on Linux due to upper-case leading character in module name used in `require()`.

## 1.1.1
 * Added: [SimpleApiParser](https://github.com/inikulin/parse5/#class-simpleapiparser).
 * Fixed: new line serialization in `<pre>`.
 * Fixed: `SYSTEM`-only `DOCTYPE` serialization.
 * Fixed: quotes serialization in `DOCTYPE` IDs.

## 1.0.0
 * First stable release, switch to semantic versioning.

## 0.8.3
 * Fixed: siblings calculation bug in `appendChild` in `htmlparser2` tree adapter.

## 0.8.1
 * Added: [TreeSerializer](https://github.com/inikulin/parse5/#class-serializer).
 * Added: [htmlparser2 tree adapter](https://github.com/inikulin/parse5/#-treeadaptershtmlparser2).

## 0.6.1
 * Fixed: incorrect `<menuitem>` handling in `<body>`.

## 0.6.0
 * Initial release.

# License
Copyright (c) 2013-2016 Ivan Nikulin (ifaaan@gmail.com, https://github.com/inikulin)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
