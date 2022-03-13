[OpenPDF](https://github.com/LibrePDF/OpenPDF) is a secure, free Java library for creating and editing PDF files with a LGPL and MPL open source license.   
OpenPDF is based on a fork of iText.   

iText has 5 known security vulnerabilities, which are listed in the [CVE details here](https://www.cvedetails.com/vulnerability-list/vendor_id-17242/Itextpdf.html). These vulnerabilities in old iText versions have been fixed in OpenPDF.

In particular, iText 2.1.7 has a serious [security vulnerability](https://www.compass-security.com/fileadmin/Datein/Research/Advisories/CSNC-2017-017_itext_xml_external_entity_attack.txt):   
`The XML parsers in iText before 5.5.12 and 7.x before 7.0.3 do not disable external entities, which might allow remote attackers to conduct XML external entity (XXE) attacks via a crafted PDF.` 

We recommend that you use [OpenPDF](https://github.com/LibrePDF/OpenPDF), for a secure and maintained PDF library.
