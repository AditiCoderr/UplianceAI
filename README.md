# UplianceAI
This repository iss craated for assignment purpose of the Upliance AI. At upliance.ai, we believe in Real Food. Zero Fuss. We’re building India’s first Smart Cooking
Companions - Upliance 1.0 and 2.0 that make everyday cooking simpler, faster, and healthier with the power of hardware and software combined. Powered by our patented upAI technology, Upliance.ai products don’t just cook; they guide, learn, and evolve with you. And we’re only getting started. With new smart products in the pipeline, we’re pushing the boundaries of what home appliances can do for young India. 

# Rock-Paper-Scissors-Plus: AI Game Referee Agent

**Submission for: AI Product Engineer (Conversational Agents) - upliance.ai**

## Project Overview

A conversational AI agent built with **Google ADK** that acts as an intelligent referee for Rock-Paper-Scissors-Plus. This demonstrates the intersection of **product thinking, logic design, and AI agent building**.

## Quick Start

1. **Open in Google Colab**: Run all cells in `rock_paper_scissors_plus.ipynb`
2. **Play the game**: Enter moves (rock/paper/scissors/bomb) when prompted
3. **Game flow**: Best of 3 rounds, bomb beats all (use once), automatic scoring


### **Core Components**
- **Intent Layer**: Understands user moves and commands
- **Logic Layer**: Enforces game rules and constraints  
- **State Layer**: Tracks scores, bomb usage, round count
- **Response Layer**: Provides clear, contextual feedback

## 🛠️ ADK Implementation

```python
# Example: Tool definition showing clean contracts
def validate_move(move: str, player_type: str, game_state: GameState) -> Dict:
    """
    ADK Tool: Validates move against game constraints
    Demonstrates: Tool contracts, constraint encoding, clear error handling
    """
