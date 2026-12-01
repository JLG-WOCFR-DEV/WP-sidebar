<!-- readme-explicatif-fr -->

# Sidebar JLG · Adapter une barre latérale au contexte

Configurer une barre latérale WordPress et présenter des liens, une recherche ou d’autres blocs selon la page.

*Version documentée sur la branche `main`, révision `8a2a9507`.*

![Démo statique de la navigation latérale.](docs/readme/01-apercu.webp)

*Démo statique de la navigation latérale.* [Source](https://github.com/JLG-WOCFR-DEV/WP-sidebar/blob/8a2a95077353861648944e3ac7ef8cc33d97c7d3/docs/demo.html)

## L’idée centrale

Le résolveur identifie le contexte de la requête. Le renderer choisit et compose ensuite la sidebar à afficher avec les réglages du site.

## Suivre le code

- [`sidebar-jlg/sidebar-jlg.php`](https://github.com/JLG-WOCFR-DEV/WP-sidebar/blob/8a2a95077353861648944e3ac7ef8cc33d97c7d3/sidebar-jlg/sidebar-jlg.php)
- [`sidebar-jlg/src/Frontend/RequestContextResolver.php`](https://github.com/JLG-WOCFR-DEV/WP-sidebar/blob/8a2a95077353861648944e3ac7ef8cc33d97c7d3/sidebar-jlg/src/Frontend/RequestContextResolver.php)
- [`sidebar-jlg/src/Frontend/SidebarRenderer.php`](https://github.com/JLG-WOCFR-DEV/WP-sidebar/blob/8a2a95077353861648944e3ac7ef8cc33d97c7d3/sidebar-jlg/src/Frontend/SidebarRenderer.php)
- [`sidebar-jlg/src/Accessibility/AuditRunner.php`](https://github.com/JLG-WOCFR-DEV/WP-sidebar/blob/8a2a95077353861648944e3ac7ef8cc33d97c7d3/sidebar-jlg/src/Accessibility/AuditRunner.php)

## Stack technique

WordPress, PHP, blocs, JavaScript et outils d’audit d’accessibilité du plugin.

## Essayer

Dans un site test, comparer l’affichage sur une page et un article, puis parcourir au clavier la recherche et les premiers liens.

Installer ou copier le dossier du plugin sur un site WordPress de test, puis activer l’extension dans l’administration.

## Pour aller plus loin

- [Guide d’origine](README-GUIDE.md)
- [Tutoriel Nodevember de yapitw, modèle éditorial](https://github.com/yapitw/nodevember/blob/main/2026/day02-furniture-v3-corner/tutorial/README.md)
