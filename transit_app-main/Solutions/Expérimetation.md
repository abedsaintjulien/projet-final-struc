## Fiche d'expérience

| Scénario                         | Heure simulée | En attente (bus / Uber) | Bus FULL | Attente moyenne | Trajet porte-à-porte | Prix moyen d'un trajet | Rythme du moteur en ×16 |
|----------------------------------|---------------|-------------------------|----------|-----------------|----------------------|------------------------|-------------------------|
| defaut                           | 22:00         | 57 / 3                  | 0        | 29 min          | 94,8 min             | 5,86$                  | 320 ticks/s             |
| gros-bus                         | 22:00         | 36 / 3                  | 0        | 24,4 min        | 86,5 min             | 5,66$                  | 320 ticks/s             |
| plus-de-bus                      | 22:00         | 17 / 3                  | 1        | 12,8 min        | 63,1 min             | 5,73$                  | 320 ticks/s             |
| flotte-uber                      | 22:00         | 217 / 0                 | 0        | 73,3 min        | 156,6 min            | 10,36$                 | 320 ticks/s             |
| demande-elevee (scenario perso.) | 22:00         | 282 / 0                 | 2        | 44,9 min        | 120,5 min            | 5,79$                  | 320 ticks/s             |


## Questions de discussion
### default
- Dans le scénario par défaut, les files d'attente ne semblent pas complètement stabilisées, puisqu'il reste 57 clients en attente du bus et 3 clients en attente d'un Uber à la fin de la simulation. Le temps d'attente moyen est de 29 minutes, ce qui indique que les clients doivent patienter assez longtemps avant d'être transportés.

####

- Les files peuvent notamment se former aux arrêts où plusieurs clients souhaitent emprunter les mêmes lignes ou effectuer des correspondances. Cela peut s'expliquer par le nombre limité de places dans les autobus et par la fréquence des passages. Même si aucun autobus n'est plein au moment de l'observation, cela ne signifie pas que tous les clients ont été transportés rapidement.

### gros-bus
- L'augmentation de la capacité des autobus à 40 places améliore les résultats de la simulation. Le nombre de clients en attente de bus passe de 57 dans le scénario par défaut à 36 dans le scénario gros-bus. Le temps d'attente moyen diminue également de 29 à 24,4 minutes.

####

- Cela montre que des autobus ayant une plus grande capacité peuvent transporter davantage de personnes et réduire les files d'attente.

####

- Cependant, un autobus de 40 places qui transporte seulement une vingtaine de personnes n'utilise pas toute sa capacité. Il pourrait donc être plus intéressant financièrement d'utiliser des autobus plus petits et plus fréquents.

### plus-de-bus