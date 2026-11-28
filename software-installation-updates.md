# Practical SQL, 2nd Edition
### A Beginner's Guide to Storytelling with Data

### Software Installation Updates

#### pgAdmin

I keep a close watch on pgAdmin development. If you experience any issues with pgAdmin function or installation, either file a ticket in this repo or email me at `practicalsqlbook@gmail.com` for assistance.

- **Windows installation**: As of PostgreSQL version 19 (released November 2026), the PostgreSQL installer by EDB has changed how it handles the pgAdmin installation. Formerly, pgAdmin was included as a component you could select via a checkbox. It's no longer listed; instead, later in the process the EDB installer asks whether you'd like to download and install the latest pgAdmin version. You can either say yes (the easiest path) or you can say no and separately download and install pgAdmin from its [Windows download page](https://www.pgadmin.org/download/pgadmin-4-windows/).

#### Windows

- **Windows 11**: Installation of PostgreSQL, as described beginning on page 4 of Chapter 1, is the same under Windows 11 as under Windows 10. However, Windows 11 has a different-style Start Menu. As a result, after installation, you will find the PostgreSQL and PostGIS folders under Start Menu > All Apps.
- **Stack Builder**: Downloading the installer for PostGIS may take a few minutes. During this time, it may seem the program is stuck, but it's not. Patience is key, I remind myself.
- **PostGIS installer updates**: The PostGIS installer for Windows now asks you to check off which components to install rather than providing individual Yes/No prompts. You can select all components including Create Spatial Database. (Applies to printings one through three of the book.)
- **Python Support via Language Pack**: The EDB installer for Windows no longer includes the Language Pack. See [this issue](https://github.com/anthonydb/practical-sql-2/issues/32) for details on how to configure Python support.
