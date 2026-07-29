# Unified Rare-Event Estimation Notebook — EDF Internship

[Version française](#version-française) · [English version](#english-version)

---

# Version française

## Présentation

Ce dépôt regroupe les travaux numériques réalisés dans le cadre de mon stage à **EDF R&D** sur l’estimation de probabilités d’événements rares.

Le fichier principal du projet est :

```text
Unified_RareEvent_LastParticle_OTBenchmark.ipynb
```

Ce notebook unifié rassemble les différentes implémentations, expériences et analyses développées autour de l’algorithme **Last Particle**, également rattaché à la famille des méthodes d’**Adaptive Multilevel Splitting**.

Il a été conçu pour servir à la fois de support expérimental, de document technique reproductible et de complément au rapport de stage.

## Contenu du notebook

Le notebook couvre notamment :

* l’estimation par Monte Carlo naïf ;
* l’algorithme Last Particle ;
* les mutations par chaînes de Markov MCMC ;
* les propositions Random-Walk Metropolis et pCN ;
* l’analyse des taux d’acceptation ;
* l’autocorrélation et l’Effective Sample Size ;
* l’étude de la diversité généalogique des particules ;
* l’analyse statistique du nombre d’itérations de l’algorithme ;
* la comparaison avec les résultats théoriques associés à une loi de Poisson ;
* plusieurs cas tests issus des travaux de Breitung ;
* des benchmarks avec la bibliothèque OpenTURNS ;
* les cellules expérimentales issues d’ASQUIOM ;
* une application à un cas thermique.

## Organisation

Le notebook est organisé en sections thématiques exécutables dans l’ordre.

Chaque cellule de code est précédée d’une explication précisant :

* l’objectif de la cellule ;
* la méthode utilisée ;
* les paramètres importants ;
* la nature des résultats attendus.

Les graphiques générés comprennent, lorsque cela est pertinent :

* un titre explicite ;
* des axes annotés ;
* une légende ;
* les principaux paramètres expérimentaux ;
* les informations nécessaires à l’interprétation du résultat.

## Mode d’exécution rapide

Le notebook peut être exécuté en **mode rapide** afin de vérifier le bon fonctionnement de l’ensemble du pipeline sans lancer immédiatement les expériences les plus coûteuses.

Les options générales d’exécution sont regroupées dans la première cellule du notebook.

Par défaut, les sections suivantes sont désactivées :

* les benchmarks OpenTURNS ;
* la batterie complète des cas de Breitung ;
* les cellules ASQUIOM originales ;
* le cas thermique ;
* certaines répétitions statistiques intensives.

Ces sections peuvent être activées individuellement en modifiant les drapeaux correspondants dans la cellule de configuration.

## Exécution recommandée

Pour une première utilisation :

1. ouvrir `Unified_RareEvent_LastParticle_OTBenchmark.ipynb` ;
2. exécuter la cellule de configuration ;
3. conserver les options du mode rapide ;
4. exécuter les cellules dans l’ordre ;
5. vérifier les résultats et les graphiques produits ;
6. activer ensuite séparément les expériences complémentaires souhaitées.

Après toute modification importante des paramètres globaux, il est recommandé de redémarrer le noyau puis d’exécuter à nouveau l’ensemble du notebook.

## Dépendances principales

Le notebook utilise principalement :

```text
numpy
scipy
pandas
matplotlib
openturns
```

Certaines sections optionnelles peuvent nécessiter des dépendances supplémentaires. Les imports correspondants sont indiqués directement dans le notebook.

## Reproductibilité

Des graines aléatoires sont fixées pour les principales expériences afin de faciliter la reproduction des résultats.

Les paramètres essentiels sont définis explicitement dans le notebook, notamment :

* le nombre de particules ;
* la dimension du problème ;
* le seuil de l’événement rare ;
* le nombre d’étapes de mutation MCMC ;
* les paramètres des lois de proposition ;
* le nombre de répétitions expérimentales.

En raison de la nature stochastique des algorithmes, de légères variations peuvent néanmoins apparaître entre deux exécutions.

## Temps de calcul

Le temps d’exécution dépend fortement des options activées.

Le mode rapide est destiné à :

* vérifier les différentes implémentations ;
* tester la cohérence du pipeline ;
* générer rapidement des résultats représentatifs.

Les benchmarks complets, les nombreuses répétitions indépendantes, les cas de Breitung en dimension élevée et le cas thermique peuvent demander un temps de calcul sensiblement plus important.

## Objectifs du projet

Ce notebook a vocation à fournir :

* une implémentation unifiée des méthodes étudiées pendant le stage ;
* une base reproductible pour les résultats du rapport ;
* une comparaison entre plusieurs stratégies de mutation MCMC ;
* des diagnostics sur la convergence et le mélange des chaînes ;
* des outils d’analyse de la diversité généalogique ;
* un cadre pour tester l’adaptation des propositions MCMC ;
* une base de comparaison avec OpenTURNS et différents cas de référence.

---

# English version

## Overview

This repository contains the numerical work carried out during my internship at **EDF R&D** on rare-event probability estimation.

The main project file is:

```text
Unified_RareEvent_LastParticle_OTBenchmark.ipynb
```

This unified notebook brings together the implementations, numerical experiments, and analyses developed around the **Last Particle algorithm**, which belongs to the family of **Adaptive Multilevel Splitting** methods.

It is intended to serve as an experimental framework, a reproducible technical document, and a companion to the internship report.

## Notebook contents

The notebook includes:

* crude Monte Carlo estimation;
* the Last Particle algorithm;
* Markov chain Monte Carlo mutation steps;
* Random-Walk Metropolis and pCN proposals;
* acceptance-rate diagnostics;
* autocorrelation and Effective Sample Size analysis;
* genealogical particle diversity;
* statistical analysis of the number of algorithm iterations;
* comparison with the associated theoretical Poisson distribution;
* several benchmark problems inspired by Breitung’s work;
* comparisons with the OpenTURNS library;
* original experimental ASQUIOM cells;
* an application to a thermal case study.

## Structure

The notebook is divided into thematic sections that are intended to be executed sequentially.

Each code cell is preceded by a short explanation describing:

* the purpose of the cell;
* the method being used;
* the main parameters;
* the expected output.

Generated figures include, whenever relevant:

* an explicit title;
* labelled axes;
* a legend;
* the main experimental parameters;
* the information required to interpret the results.

## Fast execution mode

The notebook can be executed in **fast mode** to validate the complete workflow without immediately running the most computationally intensive experiments.

The main execution options are grouped in the first configuration cell.

By default, the following sections are disabled:

* OpenTURNS benchmarks;
* the complete Breitung benchmark suite;
* the original ASQUIOM cells;
* the thermal case study;
* some computationally intensive statistical replications.

Each section can be enabled independently by modifying the corresponding flags in the configuration cell.

## Recommended execution

For a first run:

1. open `Unified_RareEvent_LastParticle_OTBenchmark.ipynb`;
2. execute the configuration cell;
3. keep the default fast-mode settings;
4. run the cells sequentially;
5. inspect the generated results and figures;
6. enable the optional experiments individually when needed.

After changing important global parameters, restarting the kernel and running the notebook from the beginning is recommended.

## Main dependencies

The notebook mainly relies on:

```text
numpy
scipy
pandas
matplotlib
openturns
```

Some optional sections may require additional dependencies. The corresponding imports are specified directly in the notebook.

## Reproducibility

Random seeds are fixed for the main experiments in order to improve reproducibility.

The main numerical parameters are explicitly defined in the notebook, including:

* the number of particles;
* the problem dimension;
* the rare-event threshold;
* the number of MCMC mutation steps;
* the proposal distribution parameters;
* the number of independent replications.

Because the algorithms are stochastic, small variations may still occur between executions.

## Computation time

The total execution time strongly depends on the enabled options.

Fast mode is intended to:

* validate the implementations;
* check the consistency of the workflow;
* quickly generate representative results.

Complete benchmarks, large numbers of independent replications, high-dimensional Breitung cases, and the thermal application may require significantly more computation time.

## Project objectives

This notebook is intended to provide:

* a unified implementation of the methods studied during the internship;
* a reproducible basis for the results presented in the report;
* a comparison of several MCMC mutation strategies;
* convergence and chain-mixing diagnostics;
* tools for analysing genealogical particle diversity;
* a framework for testing adaptive MCMC proposals;
* a comparison basis involving OpenTURNS and several reference problems.
