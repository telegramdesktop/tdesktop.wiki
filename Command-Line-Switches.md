<table>
    <tr>
        <th>Switches</th>
        <th>Use</th>
    </tr>
    <tr>
        <td>-scale 75</td>
        <td>Change interface scale to 75%</td>
    </tr>
    <tr>
        <td>-externalupdater</td>
        <td>Indicate updates are managed by external manager.<br>Having path to the binary in <code>/etc/tdesktop/externalupdater</code> will do the same.</td>
    </tr>
    <tr>
        <td>-startintray</td>
        <td>Start the app minimized to tray</td>
    </tr>
    <tr>
        <td>-workdir &lt;directory&gt;</td>
        <td>The directory with profile files. Won't work if the directory doesn't exist yet.</td>
    </tr>
</table>
<br>
Flags for debug purposes:
<table>
    <tr>
        <th>Internal Switches</th>
        <th>Use</th>
    </tr>
    <tr>
        <td>-debug</td>
        <td>Enable debug logs</td>
    </tr>
    <tr>
        <td>-freetype</td>
        <td>Use freetype font engine on Windows and macOS</td>
    </tr>
    <tr>
        <td>-many</td>
        <td>To run many instances with the same profile directory (this will lead to profile files corruption)</td>
    </tr>
    <tr>
        <td>-key</td>
        <td>Encrypted storage file name</td>
    </tr>
</table>
<br>
Service flags:
<table>
    <tr>
        <th>Internal Switches</th>
        <th>Use</th>
    </tr>
    <tr>
        <td>-- &lt;url&gt;</td>
        <td>Service flag for scheme (tg://) handler</td>
    </tr>
    <tr>
        <td>-autostart</td>
        <td>Service flag for autostart shortcut</td>
    </tr>
    <tr>
        <td>-noupdate</td>
        <td>Don't apply update at launch</td>
    </tr>
    <tr>
        <td>-sendpath &lt;file&gt;</td>
        <td>Service flag for "Send To" menu</td>
    </tr>
    <tr>
        <td>-tosettings</td>
        <td>Go to settings at launch</td>
    </tr>
    <tr>
        <td>-fixprevious</td>
        <td>Service flag for the installer to run migration code</td>
    </tr>
    <tr>
        <td>-cleanup</td>
        <td>Service flag for the installer to remove shortcuts created by options from the app settings</td>
    </tr>
</table>