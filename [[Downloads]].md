# MESA Download Page
    <h1> MESA Software Release: Public Version </h1>
    <h3>Test Software for Cardiology, Eye Care, ITI, Radiology</h3>

    <h2> Version <span lang="en-us">16.0.0</span>: 6-Nov-2013</h2>
    <p> Welcome to the MESA software distribution page. The tools are roughly divided into these
        categories: </p>
    <ul>
        <li><a href="#mir_tools">MIR MESA:</a>
            <span lang="en-us">This includes Cardiology, IT Infrastructure, and Radiology
                tests</span></li>
        <li>
            <a href="#visualization">Visualization</a> (softcopy/hardcopy consistency): DICOMScope
            from OFFIS </li>
    </ul>
    <hr />
    <h2><a name="mir_tools"></a> MIR Tools for IHE Actors</h2>
    <h3>Highly Recommended for new users of the software </h3>
    <p>Use the VMware image if possible. This has all of the MIR MESA software and data sets you
        need for testing. The database is installed and configured. The installation instructions
        refer to Ubuntu, but the process is the same for CentOS and Debian. </p>
    <table>
        <tr>
            <td><p><b>Operating System</b></p></td>
            <td><p><b>Installation Type</b></p></td>
            <td><p><b>Files You Will Need</b></p></td>
            <td><p><b>Installation</b></p>
            </td>
        </tr>
        <tr>
            <td>VMware / CentOS </td>
            <td>VMware</td>
            <td><a href="bin/CentOS-7.0-1406-x86_64_MESA_16.2.0.ova"
                    >CentOS-7.0-1406-x86_64_MESA_16.2.0.ova</a></td>
            <td><a href="../doc/pdf/mesa_install_vmware.pdf">mesa_install_vmware.pdf</a></td>
        </tr>
        <!--
  <tr>
    <td>VMware / Debian </td>
    <td>VMware</td>
    <td><a href="bin/debian-7.8.0-amd64-netinst_MESA_16.1.0.7z">debian-7.8.0-amd64-netinst_MESA_16.1.0.7z</a> (Note 7z format. Windows 7 would not compress this. You can use the 7zip program to extract the files.)</td>
    <td><a href="../doc/pdf/mesa_install_vmware.pdf">mesa_install_vmware.pdf</a></td>
  </tr>
  <tr>
    <td>VMware / Ubuntu</td>
    <td>VMware</td>
    <td><a href="bin/ubuntu-14.04.1-server-amd64_MESA_16.1.0.7z">ubuntu-14.04.1-server-amd64_MESA_16.1.0.7z</a> (Note 7z format. Windows 7 would not compress this. You can use the 7zip program to extract the files.)</td>
    <td><a href="../doc/pdf/mesa_install_vmware.pdf">mesa_install_vmware.pdf</a></td>
  </tr>
  -->
    </table>
    <h3>Install from Binary: Only Do This if You Have Used This Method Previously</h3>
    <ol>
        <li>Select/install the software for your environment</li>
        <li>Install storage files if needed for your tests</li>
    </ol>
    <table>
        <tr>
            <td><center><b>Operating System</b></center></td>
            <td><center><b>Installation Type</b></center></td>
            <td><center><b>Files You Will Need</b></center></td>
            <td><center><b>Installation</b></center></td>
        </tr>
        <tr>
            <td><p>Windows XP / SQL Server 2005 Expres</p>
                <p>Windows XP / SQL Server 2008 Express</p>
                <p>Windows 7 Enterprise / SQL 2008 </p></td>
            <td>Precompiled</td>
            <td><a href="bin/w32_MESA_16.1.0.zip">w32_MESA_16.1.0.zip</a>
                <br />perl: <a href="http://www.activestate.com">http://www.activestate.com</a></td>
            <td><a
                    href="https://wiki.ihe.net/index.php/Installation_Guide:_Windows_/_Binary"
                    >Windows Binary</a></td>
        </tr>
        <tr>
            <td>Windows XP / SQL Server 2005 Express</td>
            <td>Precompiled</td>
            <td> The SQL 2008 version above should work <a href="http://www.activestate.com"
                ></a></td>
            <td>&nbsp;</td>
        </tr>
        <tr>
            <td>All</td>
            <td>Source Code</td>
            <td>&nbsp;</td>
            <td><a href="../../Copy of 15.x/doc/pdf/mesa_install_from_source.pdf"></a></td>
        </tr>
    </table>
    <h4>Storage Files </h4>
    <p>The MESA software relies on data files which are stored in a separate directory. This is
        described in the Installation Guide. The MESA_STORAGE files are a collection of images (CR,
        CT, MR, ...) used as the inputs for various tests of integrated workflow. These are
        different from the images and presentation states used to test display consistency. </p>
    <table border="2" cellpadding="2" id="AutoNumber1">
        <tr>
            <th>File</th>
            <th>Domain(s)</th>
            <th>Description</th>
        </tr>
        <tr>
            <td>
                <a href="data/MESA-storage-A_12_5_0.zip">MESA-storage-A_12_5_0.zip</a></td>
            <td>Card, Eye Care, Rad, ITI</td>
            <td>Needed by all domains listed </td>
        </tr>
        <tr>
            <td><a href="data/MESA-storage-B_10_11_0.zip">MESA-storage-B_10_11_0.zip</a></td>
            <td>Radiology</td>
            <td>Only for Mammography tests </td>
        </tr>
        <tr>
            <td><a href="data/irwf-20080303.iso">irwf-20080303.iso</a></td>
            <td>Rad</td>
            <td><p>ISO of CD for IRWF tests </p>
                <p>IRWF-FUSION-2006 CD </p></td>
        </tr>
        <tr>
            <td><a href="data/irwf-20080303.zip">irwf-20080303.zip</a></td>
            <td>Rad</td>
            <td>zip file of the IRWF test set </td>
        </tr>
    </table>
    <p> </p>
    <hr />
    <table>
        <tr>
            <td bgcolor="#CCFFFF">
                <h2><a name="visualization"></a>Visualization Tools</h2> The test tools for
                softcopy/hardcopy consistency were developed under contract with O-Tech, Kuratorium
                OFFIS e. V., and the Institute for Microtherapy.&nbsp; The test tools and test plans
                are found on the <a href="../../12.x/display_consistency/index.html">Software
                    Consistency Page</a>. <br /> OFFIS may have newer versions of the DICOMScope
                tool. The OFFIS DICOM URL is <a href="http://dicom.offis.de"
                    >http://dicom.offis.de</a>
            </td>
        </tr>
    </table>