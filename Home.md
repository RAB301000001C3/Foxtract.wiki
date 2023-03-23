# QUICK START

For Windows: Foxtract.exe -f <places.sqlite> [--format]

Download the tool as a zip file and extract it to your desired directory.
Open the command prompt as an administrator.
Navigate to the directory where the tool was extracted using the "cd" command.
Run the ".\Setup.bat" script to install any required dependencies.
Once the setup is complete, you can use the tool with the following command:
For Linux: python3 Foxtract.py -f <places.sqlite> [--format]

Note: If you are running the Windows executable on Linux, you can use Wine to run the tool.

The tool will extract the Mozilla Firefox browser history from the supplied "places.sqlite" file and display the URL, visit count, and last visit date of the current user to the URL. You can use the optional "--format" parameter for human-readable output.

# Why Browser History?

Browser history can be a valuable source of information for incident response investigations, as it can reveal the user's activity on the system. By correlating the events found on the system with the user's browsing history, investigators can better understand the context of the incident and potentially identify the root cause.

# Goal

The goal of this tool is for the investigators to analyze a user's browsing history and correlate it with events found on the system, helping them to uncover potential threats or suspicious activity.

# Other Projects

You may want to check our other project to learn Blue Team related tasks such as Malware Analysis, Incident Response 
and Threat Hunting through: https://eyehatemalwares.com

PCAPEXTRACT: https://github.com/RAB301000001C3/PCAPEXTRACT

# Foxtract.exe 

![foxtract](https://user-images.githubusercontent.com/85085158/227180425-5be8035c-0692-4e8f-8284-02bfe2ee022c.png)

# Foxtract.py

![foxtract2](https://user-images.githubusercontent.com/85085158/227180448-f46054fd-79a5-4026-9488-06901a032d47.png)


