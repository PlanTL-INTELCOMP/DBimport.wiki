Initial checklist:

  * Make sure you have downloaded original gzip files from Semantic Scholar
  * If you are importing the whole database, it is usually a good idea to pay attention to the server capabilities (I found it difficult to build the database in a moderate amount of time with less than 96 GB RAM), and to the server configuration file (you have some hints about the important variables in the dbManager repository)
  * Copy config.cf.default into config.cf, and update the necessary sections of the file
  * Regarding the use of multiple CPUs, the code is prepared to do so by using Python multiprocessing variable. However, I found the behavior a bit unstable. Use it with precaution, and discard it if your threads seem to stop database creation progress. You can track progress status activating the verbose options of several routines.

Recommended sequential construction of the database:
The folowing actions can be taken sequentially, or one by one.

  1. Create database manually, and make sure the database name, server details, and credentials provided in file `config.cf` are correct.
  2. Drop all tables and create database schema. The schema can be modified manually at the end of file `S2manager.py`. Note that only autoincremental indexes are created initially. This is convenient to speed up the database creation process. After data has been imported, you can create indexes and foreign keys taking into consideration the queries that you expect to carry out.
```
>> python importS2.py --resetDB
```
  3. Import paper data. This will go through all files, and insert all paper information in table `S2papers`. During import, each paper will be assigned a unique identifier (autoincremental `paperID` field). Unique venues, journals, and fields of study are also learned, and unique lists are saved in tables `S2journals`, `S2venues`, and `S2fields`. Note that fields of study are also included as part of the metadata saved in table `S2papers`, but the journal and venue information are not stored to save some disk space.
```
>> python importS2.py --importPapers
```
4. Import citation data. All links between papers given by citations are stored in table `citations`, using the database `paperID` value as the identifiers for the paper nodes.
```
>> python importS2.py --importCitations
```
5. Import volume, journal and Field of Study data. This fills in tables `paperField`, `paperVenue` and `paperJournal`. These tables consist of pairs of paper ids vs field/venue/journal id, and the values refer to the autoincremental IDs generated during step 3 (--importPapers).
```
>> python importS2.py --importFields
```