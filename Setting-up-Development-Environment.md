<img src="https://user-images.githubusercontent.com/56659754/213814128-479f33dd-2018-4715-a117-a4f1babf91f6.png" alt="DFR Logo" width="350"/>


# Development Environment Setup
The DataAnalyzer is written in Java and we use Swing for the GUI. The majority of our GUI is created in the NetBeans IDE with the GUI Builder. It's because of this, we can not use other IDEs like IntelliJ. Using other IDEs could corrupt the GUI in the GUI Builder. This setup guide is mainly intended for people who are new to using GitHub and Git.

## Resources
### Required
* Java JDK: https://www.oracle.com/java/technologies/downloads/#jdk19-windows
* NetBeans IDE: https://netbeans.apache.org/download/nb13/nb13.html
* Git: https://git-scm.com/downloads
### Recommended
* Windows Terminal: https://apps.microsoft.com/store/detail/windows-terminal/9N0DX20HK701?hl=en-us&gl=us&rtc=1

## Setup
1. Make sure that you have downloaded and installed all of the required resources. Open your terminal and navigate to a folder (`cd` and `ls` are useful) where you want to download/store this code.
2. Copy the URL shown in the screenshot below. In your terminal, paste `git clone https://github.com/DallasFormulaRacing/DataAnalyzer.git` and the repository will be downloaded to your current directory.
3. Open NetBeans and navigate to File > Open Project. Here you should select the folder you cloned the repository in and NetBeans should be able to recognize it as a project.
4. To build and run the project, you can click the green play button. If that does not work, you can click the hammer icon, copy the part highlighted in red, and paste it in your terminal.
<img width="743" alt="Screenshot 2023-01-20 at 5 06 33 PM" src="https://user-images.githubusercontent.com/56659754/213821084-fe5d0bc7-afd1-46de-90fa-ae41d385ede4.png">
