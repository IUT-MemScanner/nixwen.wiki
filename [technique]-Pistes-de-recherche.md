Trouvailles autour des déboggeurs
=================================

sécurité sous Linux
-------------------
### sources
* [page wikipédia LSM](https://fr.wikipedia.org/wiki/Linux_Security_Modules)
* [les différents LSM](http://www.elinux.org/Security#Linux_Kernel_Security_Modules)
* [bribes sur Yama](https://admin-ahead.com/forum/server-security-hardening/yama-lsm/)
* [conférence sur Capsicum](https://admin-ahead.com/forum/server-security-hardening/yama-lsm/)
* [compétences de Capsicum](http://www.cl.cam.ac.uk/research/security/capsicum/)
### informations tirées
Avant une quelconque politique de sécurité, il existe un framework qui sert de base commune : Linux Security Modules (abrégé LSM). LSM fait partie intégrante du noyau Linux.
Des LSM (implémentations de ce framework) viennent alors définir la politique de sécurité. A l'heure actuelle, 5 sont reconnus par le noyau officiel (de la plus ancienne à la plus récente) :
* AppArmor
* SELinux
* Smack
* TOMOYO Linux
* Yama
* Capsicum (isolation forte des logiciels / fonctionnalités du système, détail fin des permissions)

ptrace
------
### sources
* [généralités sur ptrace, exemple de wine](http://askubuntu.com/questions/146160/what-is-the-ptrace-scope-workaround-for-wine-programs-and-are-there-any-risks#153970)
* [page wikipédia](https://en.wikipedia.org/wiki/Ptrace)
* [valeurs prises par ptrace_scope] (https://linux-audit.com/protect-ptrace-processes-kernel-yama-ptrace_scope/)
### informations tirées
ptrace est un appel système (syscall), c'est-à-dire une fonction primitive fournie par le noyau. Comme les autres syscall, ptrace est appelable directement dans un programme C (`<sys/ptrace.h>`).  
Bien entendu, comme tout outil, il est utilisable à des fins malveillantes, c'est pourquoi son utilisation est restreinte.
coder un déboggeur
------------------
[accompagnement pas-à-pas, mine d'informations](http://t-a-w.blogspot.fr/2007/03/how-to-code-debuggers.html)  


