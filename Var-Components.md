# TIHeader
<table>
    <thead>
        <tr>
            <th>Section</th>
            <th>Subsection</th>
            <th>Section Offset</th>
            <th>Length</th>
            <th>Type</th>
            <th>Description</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4>Header</td>
            <td>Magic</td>
            <td>0</td>
            <td>8</td>
            <td><code>String</code></td>
            <td>The file magic for the var</td>
            <td>Used to identify if the file is intended for the TI-82 (<code>**TI82**</code>), TI-83 (<code>**TI83**</code>), or TI-83+ and onward (<code>**TI83F*</code>)</td>
        </tr>
        <tr>
            <td>Extra</td>
            <td>8</td>
            <td>2</td>
            <td><code>Bytes</code></td>
            <td>Extra export bytes for the var</td>
            <td>Exact meaning and interpretation of these bytes is not yet determined</td>
        </tr>
        <tr>
            <td>Product ID</td>
            <td>10</td>
            <td>1</td>
            <td><code>Bytes</code></td>
            <td>The product ID for the var</td>
            <td>Used to identify the model the var was created on<sup><a href="#footnote-1">1</a></sup>, though has no actual functional ramifications</td>
        </tr>
        <tr>
            <td>Comment</td>
            <td>11</td>
            <td>42</td>
            <td><code>String</code></td>
            <td>The comment attached to the var</td>
            <td></td>
        </tr>
    </tbody>
</table>

# TIEntry

<table>
    <thead>
        <tr>
            <th>Section</th>
            <th>Subsection</th>
            <th>Section Offset</th>
            <th>Length</th>
            <th>Type</th>
            <th>Description</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td></td>
            <td>Meta Length</td>
            <td>0</td>
            <td>2</td>
            <td><code>Integer</code></td>
            <td>The length of the meta section of the entry</td>
            <td>Can be 13 (for flash) or 11 (not for flash)</td>
        </tr>
        <tr>
            <td rowspan=3>Meta</td>
            <td>Data Length</td>
            <td>0</td>
            <td>2</td>
            <td><code>Integer</code></td>
            <td>The length of the data section of the entry</td>
            <td></td>
        </tr>
        <tr>
            <td>Type ID</td>
            <td>2</td>
            <td>1</td>
            <td><code>Bytes</code></td>
            <td>The type ID of the entry</td>
            <td>Used the interpret the contents of the data section of the entry</td>
        </tr>
        <tr>
            <td>Name</td>
            <td>3</td>
            <td>8</td>
            <td>Varies</td>
            <td>The name of the entry</td>
            <td>Interpretation as text depends on the entry type; see entry pages for details</td>
        </tr>
        <tr>
            <td rowspan=2>Meta<sup><a href="#footnote-2">2</a></sup></td>
            <td>Version</td>
            <td>11</td>
            <td>1</td>
            <td><code>Integer</code></td>
            <td>The version number of the entry</td>
            <td>Only known use is for programs and other tokenized types</td>
        </tr>
        <tr>
            <td>Archived</td>
            <td>12</td>
            <td>1</td>
            <td><code>Boolean</code></td>
            <td>Whether the entry is archived</td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td>Data Length</td>
            <td>0</td>
            <td>2</td>
            <td><code>Integer</code></td>
            <td>The length of the data section of the entry</td>
            <td>Repeat of the value found in the meta section</td>
        </tr>
        <tr>
            <td>Data</td>
            <td>...</td>
            <td>...</td>
            <td>...</td>
            <td>...</td>
            <td>The data section of the entry</td>
            <td>See entry pages for subsections</td>
        </tr>
    </tbody>
</table>
<section footnotes class="footnotes">
    <ol>
        <li id="footnote-1">Does not constitute a 1-to-1 mapping to distinct models.
        <li id="footnote-2">If the entry is not for flash chips (i.e. the meta length is 11), these subsections are not present.
    </ol>
</section>