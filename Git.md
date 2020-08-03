J'ai décidé d'utiliser le workflow GitFlow qui est un des workflows git les plus utilisés. Le principe est qu'il y a deux branches sur lesquels les développeurs ne peuvent pas écrire Master et Dev.

Master étant la branche en production et Dev la branche qui permet de tester avant de merge vers Master. Lorsque je souhaite développer une nouvelle fonctionnalité, je crée une nouvelle branche, feature/{nom_feature}.

Lorsque j'ai fini mon travail, je merge ma branche dans Dev et supprime ma branche et lorsque tout est ok. La branche Dev est merge vers Master qui est la branche de production.
