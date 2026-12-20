# Lab 2: Analyze and Document Code Using GitHub Copilot

## Overview

In this lab, you will use GitHub Copilot in Visual Studio Code to understand and document a TypeScript application. You will ask Copilot to explain the codebase, review its response against the source, and generate a README for the application.

The application supports inventory replenishment. It determines which items need restocking and validates stock-keeping unit (SKU) identifiers. Your team wants to understand and document the existing code before making further changes.

This lab is adapted from [Analyze and document code using GitHub Copilot](https://microsoftlearning.github.io/mslearn-github-copilot-dev/Instructions/Labs/LAB_AK_02_analyze_document_code.html). The exercises below use the inventory manager in this repository.

## Prerequisites

You need Git 2.48 or later, Node.js 22 or later with npm, Visual Studio Code, and a GitHub account with GitHub Copilot enabled. Download Node.js from the [official website](https://nodejs.org/en/download) if necessary.

Verify your installations by running `git --version`, `node -v`, and `npm -v` in a terminal. Sign in to GitHub in Visual Studio Code and ensure Copilot is available.

## Set up the application

Open Visual Studio Code and select **Clone Git Repository...** from the Welcome page. Alternatively, open the Command Palette with **Ctrl+Shift+P** (**Cmd+Shift+P** on macOS) and run **Git: Clone**. Enter `https://github.com/mpolicht/ghc-essentials-lab02.git`, select a destination folder, and open the repository when cloning finishes.

Examine the project in the Explorer. The root contains `package.json` for project configuration and npm scripts, `tsconfig.json` for TypeScript compiler settings, and `inventoryManager.ts` for the application interfaces and functions. You do not need to install dependencies to read and discuss these files.

## Explore the codebase with Copilot

Open Copilot Chat in Visual Studio Code. In the agent or harness selector, choose the **Copilot** harness rather than **Local**. If the Copilot option is unavailable, check your sign-in, Copilot access, and Visual Studio Code version before continuing.

Open `inventoryManager.ts` in the editor and attach it to the conversation using the chat interface's context control, if needed. You can also attach `package.json` and `tsconfig.json` so Copilot can describe the project configuration. Use the interface to add context rather than typing special context references.

Ask Copilot:

> Describe the purpose of this project and explain the interfaces and functions in the attached files. Summarize the inputs, outputs, and important behavior.

Compare the response with the source code. Identify how `InventoryItem` and `RestockOrder` represent data, when `calculateRestockOrders` selects an item for replenishment, and how order quantities are calculated. Ask a follow-up question about the format accepted by `isValidSku`.

Check Copilot's claims against the implementation. For example, the code selects items whose quantity on hand is at or below the reorder point, rounds the shortage up to a multiple of the order quantity, and accepts SKUs in the format `ABC-12345`. Consider what happens with unexpected inputs rather than assuming that the code validates them.

## Generate an application README

With the same files available as context, ask Copilot:

> Create a README for this TypeScript inventory manager. Explain its purpose, project files, prerequisites, setup, available npm scripts, interfaces, and functions. Include a small usage example based on the actual code, and do not claim that features or tests exist unless the files show them.

Review the draft for accuracy and clarity. Check the example and SKU format against `inventoryManager.ts`, and check the commands against `package.json`. The package defines test scripts, but the presence of a script alone does not establish that test files exist or pass.

Save the generated application documentation as `README.md` in a separate working folder so that you do not overwrite this lab's instructions. If you choose to replace the repository's lab README with application documentation, do so deliberately on a separate branch.

## Reflect on the results

Consider whether Copilot explained the existing behavior accurately, which details required follow-up questions, and what you corrected in the generated documentation. Copilot can accelerate analysis and writing, but the source code remains the authority for what the application actually does.
