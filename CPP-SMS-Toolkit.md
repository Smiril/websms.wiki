The C++ SMS-Toolkit 1.0.0

To get the Toolkit type in Bash the following command:

         wget https://websms.at/images/websms/developer/sdks/CPP-SMS-Toolkit-1.0.0.zip

Unzip it and make Install to your System by:

        make && sudo make install

Don't want the SDK in your System After Building type:

        sudo make uninstall



**ADD Flash SMS Support**

      vi SDK/src/requests.cc

      edit line 72:55 from "0" to "1"
     
      edit line 163:55 from "0" to "1"

     Close vi and safe

     run "sh update-sdk.sh"

     run "sudo make" at the end.