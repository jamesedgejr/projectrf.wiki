I created ProjectRF to have a reporting framework that provides consistent reports for various vulnerability scanning tools.  The project started with support for Nessus, Eeye Retina, and Nmap expanded with reporting for HP WebInpect,  AppScan AppDetective, Kismet, and GFI Languard.  This project is still in its alpha stages as I’m not a top notch web program developer.  Scan results are exported to XML which is then uploaded, parsed, and imported into a backend MySQL database.  I have found this framework very useful in generating reports for my workpapers.

Currently we have a Stable-Version that has no input validation vulnerabilities.  It supports Nessus, Nexpose, Nmap, Kismet, and Dumpsec.

At the moment I have no idea if WebInspect or AppScan work.  I haven't used eEye Retina or GFI Languard in a decade so support for those tools just doesn't exist. 
