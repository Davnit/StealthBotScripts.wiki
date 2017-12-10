**Author**: Davnit / Pyro

**Description**: Allows sending and receiving encoded messages (not encryption).

**Commands**:
* /encode &lt;encoding&gt; &lt;message&gt;
  * Encodes &lt;message&gt; using the encoding specified by &lt;encoding&gt;.
* /decode &lt;encoding&gt; &lt;message&gt;
  * Decodes &lt;message&gt; using the encoding specified by &lt;encoding&gt;.
* /cencode &lt;encoding&gt; &lt;message&gt;
  * Sends the specified &lt;message&gt; using the specified &lt;encoding&gt;.
  * Messages are prefixed by a "standardized" character (compatible with SphtBot)
* /encodings
  * Lists all of the available encodings.

**Currently available encodings**:
* HEX
* ROT13
* ROT47
* INVIG
* BASE64

**Dependencies**:
* [[Chat Event Pre-Processor]]