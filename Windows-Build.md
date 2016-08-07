I saw the talk at JuliaCon 2016 online. It was very informative and well done.

Precompiled binaries are a way to go for Windows, but I think the same amount of time could be spent getting it to build automatically in the new Windows 10 shell, and this would be much more useful since the user could determine the package makeup, etc.

Hey Matt, thanks, I'm glad the presentation came off well.  How would building from the Windows 10 shell work?  Presumably the configure script will run normally, but I'm not sure about compilers.  The Linux shell can't invoke Windows executables, and I'm not sure if gcc will run inside the shell.