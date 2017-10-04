# Introduction
Nini was written because I grew tired of having to re-invent the wheel every time I switched from one development environment to another. I believe that the concept of dealing with configuration files should be simple. So I designed the Nini library to be as concise as possible while providing enough functionality so that it appeals to programmers that work in multiple environments.

Side note: you pronounce Nini like the word "ninny", which means "a simpleton".

# Architecture

The Nini library borrows from the ideas of other programming projects. Essentially it is a abstraction layer over multiple types of configuration data. Look at the diagram below. You can see that Nini is simply a thin API that abstracts the access of multiple configuration files. If you have your own proprietary configuration file you can write your own "driver" that implements the IConfigSource interface. Nini already has support for several configuration file types, and it will be adding more as time goes on.

![Nini Architecture Diagram](images/nini-diagram.png)

<span style="display:block;text-align:center">![Nini Architecture Diagram](images/nini-diagram.png)</span>

# Configuration Article and Project Links

Before I started working on Nini I performed an extensive search looking for a library that has the same functionality that I now have implemented in Nini. To save you the time looking for these yourself I've included all those that I found here. I learned a few things from them and maybe you can do the same.

**.NET Configuration File Articles:**

- [Configuration Settings File for providing application configuration data](http://www.codeproject.com/dotnet/config.asp)
- [Application and component configuration](http://www.codeproject.com/csharp/app_config.asp)
- [The CFGLite Project](http://www.codeproject.com/csharp/CFGLitepack.asp)
- [Using XML Based Configuration File in Windows Form Applications](http://www.c-sharpcorner.com/Code/2002/April/XMLConfigInWinForms.asp)

**Custom .NET Configuration Classes:**

- [An extension for a Configuration Settings class in .NET](http://www.codeproject.com/csharp/config_settings.asp)
- [Strongly Typed Configuration Class Generator for VS.NET](http://www.codeproject.com/csharp/config.asp)
- [Enhanced AppSettings Configuration Handler](http://www.codeproject.com/dotnet/EnhancedAppSettings.asp)
- [A custom configuration file AppSettings reader class](http://www.codeproject.com/csharp/Custom_Config_File_Reader.asp)
- [Handle multiple configuration files](http://www.codeproject.com/csharp/AnyConfig.asp)

**C++ / MFC Configuration Articles:**

- [Non volatile variables and configuration settings for MFC applications](http://www.codeproject.com/cpp/cfg.asp)
- [Application Configuration File Variables](http://www.codeproject.com/cpp/WinAppGlobalVars.asp)

**Other Configuration Articles:**

- [Config4j](http://www.churchillobjects.com/c/13004.html): Java configuration library

**Ini Parser Projects:**

- [iniParser](http://ndevilla.free.fr/iniparser/): stand-alone ini Parser library in ANSI C
- [LeoIni](http://kingleo.home.pages.at/?show=/development/cpp): C++ IN parser
- [INI.py](http://www.gurno.com/adam/software/index.shtml#ini): INI parser written in Python