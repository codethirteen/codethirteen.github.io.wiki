*(Format adapted from [ACE3's Coding Guidelines](http://ace3mod.com/wiki/development/coding-guidelines.html))*

To make USEC's Website code nice and uniform, the following standards are to be applied to it.  

---
### Indentation

4 spaces for indentation.

```c++
class Something: Or
{
....class Other
....{
........foo = "bar"
....}
}
```

#### Reasoning

Tabs can be tricky sometimes, especially when it comes to sharing code with others. Additionally, a lot of people tend to forget they're using tabs when they're aligning things after the first character, which causes things to fall apart when viewing the code at different tab lengths.

#### Setup

**Notepad++**  
Navigate to `Settings -> Preferences... -> Tab Settings` and change the settings accordingly.
```
Tab size: 4
[x] Replace by space
```
You may also use automatic TAB to Space function for formatting when the document has already been written using TABs, it will convert all leading TABs to Spaces as specified in the above settings.
`Edit -> Blank Operations -> TAB to Space`

---
### Newlines

Newlines at the end of files.

```c++
31: <some code>
32: }
33: <empty line>
```

#### Reasoning

Git merge doesn't function properly when merging an update on a file without newline at the end, as it will always replace the last line. Make sure there is a newline at the end of your files to prevent this and ensure good merges and nice commits.

---
### Braces

- Opening brace in own line
- Closing brace in own line, same level of indentation as opening brace

**Yes:**
```c++
class Something: Or
{
  class Other
  {
    foo = "bar";
  }
}
```

**No:**
```c++
class Something: Or {
  class Other {
    foo = "bar";
  }

```

**No:**
```c++
class Something : Or {
  class Other {
    foo = "bar";
    };
  };
```

In cases where you , e.g, have a lot of one-liner classes, you can use something like this to save space:

```c++
class One {foo = 1;};
class Two {foo = 2;};
class Three {foo = 3;};
```

#### Reasoning

Putting the opening brace in it's own line wastes a lot of space, and keeping the closing brace on the same level as the keyword makes it easier to recognize what exactly the brace closes.
