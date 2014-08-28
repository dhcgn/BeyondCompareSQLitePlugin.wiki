This is a very simple tool to dump a SQLlite file to a text file.
My use case is to use this in Beyond Compare, so I can compare SQLite files very easy.

The usage is very simple, just create a new file format in Beyond Compare and add this tool as the conversion tool.

BeyondCompareSqlLite.CLI.exe %s %t

At the moment this executable takes two arguments, the source (SQLite) and the target (text file).

So now you can compare SQLite files with Beyond Compare 3 und Beyond Compare 4.