
* stop daitss

* In daitss-config.yml file, change the skip-undefied under the core.fcla.edu setting -> transform_service to true:
    skip_undefined:          true  

* In daitss-config.yml, comment out the following line in transform.fcla.edu (adding the # comment out the line)
    
    \# pdf_norm:
        
    \#    instruction:     instruction:            /opt/pdfapilot/pdfaPilot $INPUT_FILE$ --fontfolder=/usr/share/fonts/msttcorefonts/ --onlypdfa --substitute --outputfile=$OUTPUT_FILE$ --report=XML,IFNOPDFA,PATH=$REPORT_FILE$ 

    \#    extension:             .pdf

    \#    identifier:            pdf/norm/v1.0.0

    \#    software:              callas pdfaPilot CLI 3.1.156 (x64) 2000-2012 callas software gmb    

    \#    report_file:           pdfapilot_report.xml
 
* start daitss

* abort and resubmit the problem packages (there is also an option to reset and do-over but it also requires removing the normalized directory in package work space but it need to be done very carefully.)

* After those problem packages are archived, turn on the PDF normalization again by reverting the process