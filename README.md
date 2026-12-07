# Génération de QCM en français à partir de cours PDF

## Module

IA Générative & NLP — ENET'Com, IDSD (SD) 3ᵉ année

## Étudiants

- Raghye Meissara Bilal
- Taleb Ahmed

## Description

Ce projet génère des QCM en français à partir d'un cours PDF.

Le système réalise les étapes suivantes :

1. ingestion du PDF ;
2. extraction et nettoyage du texte ;
3. fusion des diapositives animées ;
4. extraction et description des figures ;
5. découpage sémantique ;
6. génération des embeddings ;
7. recherche BM25 et recherche dense ;
8. fusion hybride et re-ranking ;
9. génération des questions et distracteurs ;
10. contrôle de fidélité et évaluation.

## Modèles utilisés

- `BAAI/bge-m3` pour les embeddings ;
- `BAAI/bge-reranker-v2-m3` pour le re-ranking ;
- `qwen/qwen3.8-27b` pour la vision et la génération ;
- `openai/gpt-oss-20b` pour l'extraction et la critique ;
- `openai/gpt-oss-120b` pour l'évaluation finale.

## Utilisation

Ouvrir le fichier :

Projet_QCM_RAG_v5.ipynb
