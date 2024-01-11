### TIAppVar

    Parser for application variables (appvars)

    An appvar is a sized block of data, to be interpreted by the corresponding app as desired.
    Certain common formats, such as compiled Python modules, are denoted by a header at the start of the data block.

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
            <td rowspan=2>Calc Data</td>
            <td>Length</td>
            <td>0</td>
            <td>2</td>
            <td><code>Integer</code></td>
            <td>The length of this entry's user data section</td>
            <td>
                <ul>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Data</td>
            <td>2</td>
            <td>-2</td>
            <td><code>SizedData</code></td>
            <td></td>
            <td>
                <ul>
                </ul>
            </td>
        </tr>
    </tbody>
</table>
