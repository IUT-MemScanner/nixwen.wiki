Trouvailles autour des déboggeurs
=================================

ptrace
------  
### Sources  
* [généralités sur ptrace, exemple de wine](http://askubuntu.com/questions/146160/what-is-the-ptrace-scope-workaround-for-wine-programs-and-are-there-any-risks#153970)
* [page wikipédia](https://en.wikipedia.org/wiki/Ptrace)  
### Informations tirées  
ptrace est un appel système (syscall), c'est-à-dire une fonction primitive fournie par le noyau. Comme les autres syscall, ptrace est appelable directement dans un programme C (`<sys/ptrace.h>`).  

coder un déboggeur
------------------  
### Sources  
* [accompagnement pas-à-pas, mine d'informations](http://t-a-w.blogspot.fr/2007/03/how-to-code-debuggers.html)  
### Informations tirées  

