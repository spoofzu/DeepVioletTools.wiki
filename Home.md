# Welcome to the DeepVioletTools wiki!

The DeepVioletTools project is a reference project for [DeepViolet API](https://github.com/spoofzu/DeepViolet/wiki).  These reference tools demonstrate the feature of the DeepViolet API.  The tools project includes a command line reference for those that like scripting and a UI that can be run from the desktop.

## RUNNING FROM DESKTOP

Simply double-click on the dvUI.jar on your desktop or launch the desktop application from the command line.  

Note: there are no command line options when staring the DeepViolet GUI from the command line.
```
java -jar dvUI.jar
```
![deepviolet-git](https://cloud.githubusercontent.com/assets/8450615/14919921/e04f22c4-0ddf-11e6-9d16-2b15e1a57c37.jpg)

## RUNNING FROM COMMAND LINE

The following command line executes a scan against www.github.com and includes all reporting sections.  The output of the report is the same as the sample included in this file.
```
java -jar dvCMD.jar -serverurl https://www.github.com/
```

The following command line produces the same report but specifies each report section individually.  Including less sections increases the speed of the scan.
```
java -jar dvCMD.jar -serverurl https://www.github.com/ -s thrcisn
```

The following command line exports the certificate on www.github.com to a PEM encoded file for offline use.
```
java -jar dvCMD.jar -serverurl https://www.github.com/ -wc ~/milton/DeepViolet/github.pem
```

Conversely the following command line reads a PEM encoded certificate and generates a report ('s' option) by default.  Note: the -rc option is mututually exclusive with other options.  The primary reason is that -rc is an offline reporting function.  Whereas other options are applicable for online servers.

```
java -jar dvCMD.jar -rc ~/milton/DeepViolet/github.pem
```

If you need some help while your in the shell, command line help is available.

```
java -jar dvCMD.jar -h
```

The previous help command produces output like the following.<br/>
![dvcmd-snapshot](https://cloud.githubusercontent.com/assets/8450615/15344407/8209d2ba-1c5b-11e6-9321-3397ba35359d.png)

## DEEPVIOLET API IN YOUR PROJECT

Include DeepViolet API within your own Java project to extend your projects SSL/TLS scanning capabilities.  To get started check out the samples package, [com.mps.deepviolet.api.samples](https://github.com/spoofzu/DeepViolet/tree/master/src/main/java/com/mps/deepviolet/api/samples)
Generate your own JavaDocs or view the pregenerated API documentation available in the docs folder.  

## FEATURE REQUESTS & BUG REPORTS

[See DeepViolet Wiki](https://github.com/spoofzu/DeepViolet/wiki)
<i>This project leverages the works of other open source community projects and is provided for educational purposes.  Use at your own risk.  See LICENSE for further information.</i>

