Autour des déboggeurs
=====================

La sécurité sous Linux
----------------------

Afin de pouvoir tracer un processus voire agir dessus, des autorisations (hors aspect légal sont nécessaires). En effet la politique de sécurité du système va venir interférer.[technique] Document ressource

### Sources
* [page wikipédia LSM](https://fr.wikipedia.org/wiki/Linux_Security_Modules)
* [les différents LSM](http://www.elinux.org/Security#Linux_Kernel_Security_Modules)
* [bribes sur Yama](https://admin-ahead.com/forum/server-security-hardening/yama-lsm/)
* [conférence sur Capsicum](https://admin-ahead.com/forum/server-security-hardening/yama-lsm/)
* [fonctionnalités de Capsicum](http://www.cl.cam.ac.uk/research/security/capsicum/)

### Ouvrages Pages
Pistes d'ouvrages au CDI, avec : (cote) [en lecture]. A vérifier s'ils nous sont utiles ; certains sont dans la bibliographie des modules d'ISI et de PSE.
* Computer systems, a programmer's perspective,  Bryant and O'Hallaron, (890-128) [patrick]
* Computer architecture, a quantitative approach, Hennessy and Patterson, (890-28)
* Computer Organizarion and design, the hardware/software interface, Hennessy and Patterson, (890-27)
* Architecture de l'ordinateur, Tanenbaum, (890-25)

### Informations extraites  
Avant une quelconque politique de sécurité, il existe un framework qui sert de base commune : Linux Security Modules (abrégé LSM). LSM fait partie intégrante du noyau Linux, bien que remis en cause lors de son implantation dans le noyau Linux 2.6 pour des raisons de sécurité. Cependant, dû à l'évolution du noyau et de LSM, cette critique n'est plus d'actualité.
Des LSM (implémentations de ce framework) viennent alors définir la politique de sécurité. A l'heure actuelle, 5 sont reconnus par le noyau officiel (de la plus ancienne à la plus récente) :
* AppArmor
* SELinux
* Smack
* TOMOYO Linux
* Yama

On peut également citer Capsicum, plus récent, qui a la particularité d'isoler fortement les logiciels ou les fonctionnalités du système et de détailler finement les permissions.

ptrace
------

### Sources
* [généralités sur ptrace, exemple de wine](http://askubuntu.com/questions/146160/what-is-the-ptrace-scope-workaround-for-wine-programs-and-are-there-any-risks#153970)
* [page wikipédia](https://en.wikipedia.org/wiki/Ptrace)
* [valeurs prises par ptrace_scope] (https://linux-audit.com/protect-ptrace-processes-kernel-yama-ptrace_scope/)

### Informations extraites
ptrace est un appel système (syscall), c'est-à-dire une fonction primitive fournie par le noyau. Comme les autres syscall, ptrace est appelable directement dans un programme C (`<sys/ptrace.h>`).  
Bien entendu, comme tout outil, il est utilisable à des fins malveillantes, c'est pourquoi son utilisation est restreinte.

Autres liens ressources
-----------------------
[Codage pas-à-pas d'un déboggeur](http://t-a-w.blogspot.fr/2007/03/how-to-code-debuggers.html)  
[Présentation d'un développement POC (en anglais)](https://realm.io/news/tryswift-samuel-giddins-building-tiny-compiler-swift-ios/)


Récupération du domaine du programme et du stack
------------------------------------------------
```bash
grep "\[stack\]" maps | cut -d "-" -f1 # début du stack
grep "\[stack\]" maps | cut -d " " -f1 | cut -d "-" -f2 # fin du stack
grep "zsh$" maps | head -1 | cut -d "-" -f1 # début du programme
grep "zsh$" maps | tail -1 | cut -d " " -f1 | cut -d "-" -f2 # fin du programme
```