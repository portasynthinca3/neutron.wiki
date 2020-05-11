# Introduction
Neutron supports executable files from version 0.6.0. The format of these files is `ELF`. The system does **not** support dynamic linking and shared libraries for now.\
The suggested way of writing applications is to use the application builder. It's pretty convenient, I use it myself. Amongst other things it also provides you with a standard library you can use.\
This documentation is split up in two main parts: documentation for [[System Calls]] and documentation on [[How to Write Applications Using the Builder]].