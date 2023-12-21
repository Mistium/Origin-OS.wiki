# Organisation

Files are stored in one massive array that is saved and loaded from local storage when the user loads originOS

Each file has 14 entries

Those entries consist of:


1. **type**:
   - Represents the file type, indicated by its file extension (e.g., .osl, .icn, .txt).

2. **name**:
   - A string representing the name of the file.

3. **location**:
   - A file path indicating the location of the file.

4. **data**,
5. **data2**,
6. **data3**,
7. **data4**:
    - These are fields for various data associated with the file. Each field may store different data related to the file.

8. **id**:
    - The identifier for the file, which could be used for referencing or accessing it.

9. **created**:
    - A Unicode timestamp indicating when the file was created.

10. **edited**:
    - A Unicode timestamp indicating when the file was last edited.

11. **icon**:
    - The code for the file's icon, which is displayed when rendering the file.

12. **size**:
    - Stores the size of the file and potentially any files it contains.

13. **permissions**:
    - Stores the permissions needed to access this file by any application.

14. **Uuid**:
    - A unique identifier for the system to use for each file (you don’t need to worry about this)