# How Do I...?

The following list is a list of common questions about how to convert specific patterns.  If you don't see yours, feel free to ask.

## Conversion Puzzles:

- [Control Arrays](https://github.com/bhoogter/VB6TocSharp/wiki/How-Do-I-Implement-Control-Arrays-(without-or-without-dynamic-loading))
- [Control Tags](https://github.com/bhoogter/VB6TocSharp/wiki/How-Do-I-Work-Around-the-Lack-of-a-Tag-Property%3F)
- [Timers](https://github.com/bhoogter/VB6TocSharp/wiki/How-Do-I-Implement-VB6-Timers%3F)
- [Val(...)](https://github.com/bhoogter/VB6TocSharp/wiki/Using-Val(...))
- [VB6 File Access](https://github.com/bhoogter/VB6TocSharp/wiki/VB6-File-Access)
- [ADODB Field Access](https://github.com/bhoogter/VB6TocSharp/wiki/ADODB)

## Workable Workarounds

The [Extras](https://github.com/bhoogter/VB6TocSharp/blob/master/extras) folder contains a few viable work-arounds to some common problems:

- [Recordset.cs](https://github.com/bhoogter/VB6TocSharp/blob/master/extras/Recordset.cs) - Gives you much of the ADODB feel without changing too much.  Also can be customized to extend.
- [FixedWidthRecord.cs](https://github.com/bhoogter/VB6TocSharp/blob/master/extras/FixedWidthRecord.cs) - A stand-in mapper to handle any 'fixed-length' records, common to VB6.
- [CsvRecord.cs](https://github.com/bhoogter/VB6TocSharp/blob/master/extras/FixedWidthRecord.cs) - Built from the same base as the `FixedWidthRecord`, provides a common interface to read/write CSV files.