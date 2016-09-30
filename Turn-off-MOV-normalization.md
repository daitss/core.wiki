
* stop daitss
* In daitss-config.yml file, change the skip-undefied under the core.fcla.edu setting -> transform_service to true:
    skip_undefined:          true  
* In daitss-config.yml, comment out the following line in transform.fcla.edu (adding the # comment out the line)
    
    \#    mov_norm:

    \#        instruction:             /usr/bin/lqt_transcode -ac rawaudio -vc mjpa $INPUT_FILE$ $OUTPUT_FILE$

    \#        extension:               .mov

    \#        identifier:              mov/norm/v0.1.1

    \#        software:                libquicktime 1.2.4, depends_lib gettext, jpeg, libiconv, libpng, zlib, ffmpeg, faac, faad2, libvorbis, libogg, lame    

* start daitss

* abort and resubmit the MOV package (there is also an option to reset and do-over but it also requires removing the normalized directory in package work space but it need to be done very carefully.)

* After those problem packages are archived, turn on the MOV normalization again by reverting the process