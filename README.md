# Rapport : Portage de la Nanostack (Wi-SUN) sur Zephyr RTOS

Rapport du Travail de Bachelor de **Benoît Delay**. HEIG-VD, département TIC, filière Informatique et systèmes de communication, orientation Informatique embarquée, 2025-26. Travail encadré par le Prof. Pierre Favrat.

## Résumé

Le standard de réseau maillé sub-GHz **Wi-SUN** est une référence pour les déploiements IoT de type Smart City. Sa pile open-source de référence, la **Nanostack**, était liée à Mbed OS, abandonné en 2024. Ce travail porte la Nanostack sous **Zephyr RTOS**, sous forme de module externe, grâce à :

- une couche d'adaptation système (timers, sections critiques, aléa) ;
- la cryptographie de liaison via Mbed TLS ;
- deux ponts logiciels (Ethernet et radio) qui injectent les trames de couche 2 dans la pile via des sockets `AF_PACKET`.

Validation sur matériel (TI CC1352P7 et STM32F769) :

- le pont Ethernet fonctionne (SLAAC, ping6 < 1 ms, TCP) ;
- les échanges de trames radio entre un routeur de bordure et un nœud sont démontrés ;
- une limitation du pilote radio de Zephyr impose de rester sur le canal 0 (868.3 MHz).

## Contenu

```
Rapport/Travail de Bachelor (TB)/
├── main.typ                              # Point d'entrée du rapport
├── vars.typ                              # Titre, auteur, superviseur, résumé
├── chapters/                             # Chapitres (introduction, cahier des charges, planification,
│                                         #  état de l'art, stratégie, implémentation, validation, conclusion)
├── image/                                # Figures, captures Wireshark, diagrammes de Gantt
├── sources/                              # Sources Mermaid des diagrammes
├── bibliography.bib                      # Bibliographie
├── template/                             # Template Typst HEIG-VD
├── affiche/                              # Affiche du TB (Typst + PDF)
├── TRAVAIL_BACHELOR_DELAY_BENOIT.pdf     # Rapport final
└── TRAVAIL_INTERMEIARE_TB_DELAY_BENOIT.pdf  # Rapport intermédiaire
```

## Compiler le rapport

Le rapport est écrit en [Typst](https://typst.app). Il utilise le paquet `@preview/oxdraw`, téléchargé automatiquement.

```sh
cd "Rapport/Travail de Bachelor (TB)"
typst compile main.typ TRAVAIL_BACHELOR_DELAY_BENOIT.pdf
typst compile affiche/main.typ affiche/Affiche_DELAY_BENOIT.pdf
```

Pour recompiler à chaque modification : `typst watch main.typ`.

## Dépôts liés

- [zephyr-nanostack](https://github.com/Travail-de-Bachelor-Delay-Benoit/zephyr-nanostack) : le module Zephyr (port de la Nanostack).
- Applications de test (`app_ethernet`, `app_border_router`, `app_device_node`) : démonstrateurs utilisés dans le chapitre *Validation*.

## Licence

Template : Apache-2.0, voir `LICENSE`. Il est adapté du [template LaTeX HEIG-VD](https://github.com/sylvain-pasini/HEIG-VD-latex-template-for-TB).
