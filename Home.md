Welcome to the File_Map wiki!
# File Map Wiki

## About File Map
![Image](https://github.com/user-attachments/assets/32e162ba-90d7-4818-9896-c48e441fb078)

## Installing

## Using

### Filemap Databases

Filemap stores information in SQLite databases. You can use one or several databases. 
![Image](https://github.com/user-attachments/assets/ddcee002-ac1b-4e38-9a62-40a3df8298f2)


When you run the program you can call the program using to load your database.

Program will search for `/db_Files/test_files_db.db` unprotected database, if it exists will open it directly.


For non protected database:
- ```file_map_main path/to/file/database.db```

For protected database:
- ```file_map_main path/to/file/database.db password path/to/file/keyfile```

For non protected multiple databases:
- ```file_map_main path/to/file1/database1.db path/to/file2/database2.db ...```

For protected database:
- ```file_map_main path/to/file1/database1.db path/to/file2/database2.db ... password1 password2 ... path/to/file1/keyfile1 path/to/file2/keyfile2 ...```

Or you can add/remove databases within the program `FileMap ──> Handle Databases ──> Append Database File/Remove Database File`
it will prompt for password and keyfile.

Databases must be activated to be used: When you load them from code they will automatically be activated. 
You can activate/deactivate databases with `FileMap ──> Handle Databases ──> Activate Database File/Deactivate Database File`

Database Content:
![Image](https://github.com/user-attachments/assets/96374dad-a4e3-47a3-86b3-d985bfb3e947)
Each database contains several tables: 
- A reference table: Reference Map
- Mapped tables: Single Map 

### Reference Map
![Image](https://github.com/user-attachments/assets/6f9a8028-60e0-4af8-b4f4-d1e53a6c64f2)
The reference map contains information of each map.
Explicitly:
![Image](https://github.com/user-attachments/assets/831dbfb1-4cdb-4bc0-9b8b-604ea717d02b)

### File Maps
![Image](https://github.com/user-attachments/assets/ae69f236-c83e-4906-8b1a-67be2c34fdeb)
Each Map holds the information of the map contains information of the mapped files in a device.
![Image](https://github.com/user-attachments/assets/755cf0f6-f0d1-474b-923b-77bd470f577b)
Explicitly hold the following metadata:
![Image](https://github.com/user-attachments/assets/2c4e407c-ed0c-43bb-974f-dc47d5b57de8)

### Mapping
A Map is a recopilation of file contents and metadata within a single device path. 

When you enter the `FileMap ──> Mapping` a summary of the maps available in the Active databases will be displayed.

You can Create/Delete Maps with `FileMap ──> Mapping ──> Create New Map/Delete Map`

There are two types of Maps: 
- Shallow
- Deep

![Image](https://github.com/user-attachments/assets/c2c4bdf0-1530-48d9-915b-e9d7a7a0112f)

The shallow map includes all metadata except the md5 calculation. The md5 calculation is very fast for small files, yet it can take several seconds depending the size of each file.

To map a complete structure takes several minutes. You can make a faster mapping of the files using the shallow map option, but be aware it will take more time to convert the Shallow map to a Deep map, rather than directly mapping a Deep File. Its important to let the Shallow/Fast process finish to have the complete file structure inside the map.

You can interrupt the process while mapping at any time, it will keep the already mapped files. If you interrupt the process between the Shallow process or the Fast process, your Map will be incomplete, meaning files will be missed in the Map. Fast mapping process will calculate all md5 for files under 50Mb and leave the >50Mb for the Thread. The Thread only calculates md5 values for the missing files. 

If you interrupt the process during the Thread the map can be continued again by using `FileMap ──> Mapping ──> Continue Mapping`.


  

## File Map Main Menu
![Image](https://github.com/user-attachments/assets/8e5679af-d589-445b-86d5-1d257bc01d09)

## File Map Menu Structure
```
File Map
|├── About
|├── Rescan Devices
|└── Handle Databases
|  ├── Create New Database File
|  ├── Append Database File
|  ├── Remove Database File
|  ├── Activate Database File
|  ├── Deactivate Database File
|  ├── Back
|└── Mapping
|  ├── Create New Map
|  ├── Delete Map
|  ├── Clone Map
|  ├── Rename Map
|  ├── Update Map
|  ├── Shallow Compare Maps
|  ├── Deep Compare Maps
|  ├── Deepen Shallow Map
|  ├── Continue Mapping
|  ├── Process Map
|  ├── Search in Maps
|  ├── Back
|└── Backup
|  ├── Backup of Map base
|  ├── Backup of Selection Map
|  ├── Backup compare
|└── Selection
|  └── --> Select a selection map
|    ├── Browse Tree
|    ├── Browse Directories
|    ├── Search Map
|    ├── Edit Selection from Origin
|    ├── Selection Map Action
|    ├── Back
|└── Sort
|  ├── Select active Files/Directories
|  ├── Select Mapped Files/Directories
|  ├── Deselect Files/Directories
|  ├── Selection to Map
|  ├── Save Selection to File
|  ├── Load Selection from File
|  ├── Process Selection
|  ├── Back
|├── Exit
```


