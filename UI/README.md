# Near Synonyms Project

See the [repository overview](../README.md) for the project context, team contributions, and selected source files.

## Overview

The _Near Synonyms_ project is an innovative educational tool designed to help users understand the subtle differences between near-synonym words. Using advanced Natural Language Processing (NLP) techniques, the app identifies the most contextually appropriate synonym in various scenarios. The project features both learning and gaming components to enhance user comprehension.

## Features

- **Interactive Learning Mode**:

  - Presents two near-synonym words with example sentences.
  - Users must select the correct synonym based on context.

- **Game Mode**:

  - Timed quizzes with ten questions.
  - Dynamic difficulty adjustments and real-time feedback.

- **AI-Generated Explanations**:
  - After a synonym is selected, users receive an explanation of why their choice was correct or incorrect.
  - Explanations are generated using OpenAI's GPT-3.5.

## Technology Stack

- **Frontend**: React Native
- **Backend**: Node.js with OpenAI API integration
- **Navigation**: React Navigation
- **Backend hosting (team project)**: AWS (EC2)
- **Styling**: Custom React Native styles
- **Version Control**: Git and GitHub

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/GuyBenja/NearSynonymsProject.git
   ```

2. Navigate to the project directory:

   ```bash
   cd NearSynonymsProject/UI
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm start
   ```

The commands above reflect the original development setup. The app depends on compatible Expo tooling, Clerk configuration, and external services; a clean end-to-end run has not been reverified. Do not distribute private OpenAI or other service credentials in a mobile app. Use a secure server-side integration for production AI requests.

## Usage

- **Learn Mode**: Users are presented with two similar words and asked to choose the most fitting word for the given sentence.
- **Game Mode**: Players answer timed synonym questions to test their knowledge.
- **Profile and History**: Users can manage their preferences and review prior quiz results.

