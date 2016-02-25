# Filesystem

### Basic concepts

An object of class **[path](http://www.boost.org/doc/libs/1_47_0/libs/filesystem/v3/doc/reference.html#class-path)** represents a path, and contains a pathname Such an object is concerned only with the lexical and syntactic aspects of a path. The **path** may not actually exist in external storage, and may contain pathnames which are not even valid for the current operating system.

Boost.Filesystem's **[directory_iterator](http://www.boost.org/doc/libs/1_47_0/libs/filesystem/v3/doc/reference.html#Class-directory_iterator)** class is just what we need here. It follows the general pattern of the standard library's **istream_iterator**. Constructed from a path, it iterates over the contents of the directory. A default constructed **directory_iterator** acts as the end iterator.

The value type of **directory_iterator** is **[directory_entry](http://www.boost.org/doc/libs/1_47_0/libs/filesystem/v3/doc/reference.html#Class-directory_entry)**. A **directory_entry** object can be used directly, but can also be passed to path arguments in function calls. A **directory_entry** object stores a path object, a **file_status** object for non-symbolic link status, and a **file_status** object for symbolic link status. The **file_status** objects act as value caches.

***

    void copy(const path& from, const path& to);
    void copy(const path& from, const path& to, system::error_code& ec);
Effects: As if

    file_status s(symlink_status(from[, ec]));
    if(is_symlink(s))
      copy_symlink(from, to[, ec]);
    else if(is_directory(s))
      copy_directory(from, to[, ec]);
    else if(is_regular_file(s))
      copy_file(from, to, copy_option::fail_if_exists[, ec]);
    else

***

    void copy_file(const path& from, const path& to);
    void copy_file(const path& from, const path& to, system::error_code& ec);
Effects: 

    copy_file(from, to, copy_option::fail_if_exists[, ec]).

***
**Hard link**: A link to an existing file. Some file systems support multiple hard links to a file. If the last hard link to a file is removed, the file itself is removed.

**Symbolic link**: A type of file with the property that when the file is encountered during pathname resolution, a string stored by the file is used to modify the pathname resolution.

Programs performing directory iteration may wish to test if the path obtained by dereferencing a directory iterator actually exists. It could be a symbolic link to a non-existent file. Programs recursively walking directory trees for purposes of removing and renaming entries may wish to avoid following symbolic links.

[_Note_: Some operating systems do not support symbolic links at all or support them only for regular files. Windows prior to Vista, for example, did not support symbolic links. Some file systems do not support symbolic links regardless of the operating system - the FAT system used on floppy discs, memory cards and flash drives, for example. Thus symbolic links should only be used if these situations are not concerns, or if workarounds are provided. -- _end note_]

[_Note_: Some operating systems do not support hard links at all or support them only for regular files. Some file systems do not support hard links regardless of the operating system - the FAT system used on floppy discs, memory cards and flash drives, for example. Some file systems limit the number of links per file. Thus hard links should only be used if these situations are not concerns, or if workarounds are provided. -- _end note_]


###Update

    path read_symlink(const path& p);
    path read_symlink(const path& p, system::error_code& ec);


Returns:  If p resolves to a symbolic link, a path object containing the contents of that symbolic link. Otherwise an empty path object.
***

Boost Filesystem supports displaying hidden, system files and links, but in program like ours we should avoid this ones.
So we should check files with [is_regular_file](http://www.boost.org/doc/libs/1_46_0/libs/filesystem/v3/doc/reference.html#is_regular_file) before using them:

    bool is_regular_file(file_status s);

Returns: s.type() == regular_file

Throws: Nothing.

***

    bool is_regular_file(const path& p);

Returns: is_regular_file(status(p)).

Throws: filesystem_error if status(p) would throw filesystem_error.

***

README files can be proccesed in same way with some checks. It is all depends on needs.