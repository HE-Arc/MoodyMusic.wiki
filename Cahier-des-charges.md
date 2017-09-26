# Introduction

Et si le choix automatique de musique en fonctions de nos humeurs et de nos état d'âmes devenait à la portée de chacun dans sa maison ou sur son lieu de travail !

L'objectif de ce travail est de concevoir et de réaliser un prototype d'un système de sélection de morceau de musique en fonction de nos émotions. Il s'agit dans un premier temps d'étudier et de choisir une solution de classification d'émotion en se basant sur des images prise par smartphone. Par la suite développer un système d'expert simple (en se basant sur des règles simplifiées) pour proposer à l'utilisateur une musique appropriée.

Ce projet est réalisé dans le cadre du cours P3 d'automne de la Haute-Ecole Arc. Les quelques paragraphes qui suivent présente le cahier des charges fixé pour ce projet.

# Description des fonctionnalités

Ce chapitre décrit les fonctionnalités imaginées pour le logiciel. Il est divisé en trois catégories classant les différentes propriétés de l'application en fonction de leur importance.

## Fonctionnalités de base

### Reconnaissance d'émotion

L'application est capable de prendre un cliché via le capteur frontal du smartphone. Ce cliché est analysé afin de détecter un visage ainsi qu'une émotion/humeur associée.

### Génération de playlist pour une humeur donnée

Les musiques présentes sur le téléphone sont triées en plusieurs playlists selon les humeurs qu'elles suscitent. Ces playlists sont affiché à l'utilisateur.

## Fonctionnalités intermédiaires

### Lecteur de playlist

L'application possède un écran de lecture musical. Ce lecteur permet de lire les musiques d'une des playlists généré. Les boutons de navigation classique d'un lecteur tel que pause/play, précédent/suivant, sont disponible pour naviguer au travers d'une playlist.

### Paramétrage

## Fonctionnalités avancées

### Tutoriel première utilisation

A la première utilisation de l'application un message de bienvenue ainsi qu'un tutoriel d'utilisation est affiché.

# Objectifs secondaire

## Lecteur de musique

L'objectif principale de ce projet n'est pas de créer une application de lecture de musique tel qu'il en existe des centaine. Cependant, afin de rendre l'application plus versatile un lecteur de musique pourrait être implémenté. Ce derniers permettrait à l'utilisateur de lire ses musique sans être obligé d'utiliser une playlist généré par l'application.
