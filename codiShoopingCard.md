Una Pull Request (PR) és una petició formal que un desenvolupador fa dins d'una plataforma com GitHub o GitLab per proposar que els canvis d'una branca (o d'un fork) s'integrin (facin merge) dins d'una altra branca principal (com main).

Per a què serveix?

Serveix com a punt de control i revisió abans d'incorporar codi nou a un projecte. En lloc de fusionar els canvis directament, s'obre una conversa al voltant del codi modificat perquè altres membres de l'equip el puguin llegir, comentar, provar i aprovar abans que passi a producció.

Avantatges i Desavantatges


Avantatges	Desavantatges
Revisió de codi (Code Review): Permet detectar errors i millorar la qualitat del codi abans d'integrar-lo.	Alenteix el procés: Esperar que algú revisi i aprovi la PR pot retardar el lliurament dels canvis.
Protecció de la branca principal: Evita que ningú trenqui el projecte pujant codi defectuós directament a main.	Conflictes de fusió: Si una PR triga molt a aprovar-se, el codi de main avança i apareixen conflictes difícils de resoldre.
Col·laboració i debat: Facilita deixar comentaris línia per línia i discutir solucions tècniques en equip.	Sobrecàrrega de treball: Revisar PRs molt grans o constants treu temps als desenvolupadors de les seves pròpies tasques.
Proves automàtiques (CI/CD): Permet executar tests automàtics per assegurar que tot funciona abans d'acceptar el merge.	Burocràcia en canvis menors: Fer tot el procés per a una correcció minúscula (ex. una falta d'ortografia) pot resultar feixuc.
