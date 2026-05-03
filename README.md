# Samsung_EnnovateX
Kailash and Sai Vignesh's submission for the Samsung EnnovateX AX Hackathon 2026

**Traditional Pipeline:**
1. Remove Noise
2. Seperate voices
3. Convert all voices to text
4. Find commands in the text
5. Process it

**Our Pipeline:**
1. Detect command like pattern
2. Extract that part
3. Process it 

**Phase - 1: Training : Make the model separate voices**

Goal: Make the model separate voices

Asteroid : Python Library for audio separation
Convo-TasNet : AI model that gives separated voices as outputs for a mixed audio input
LibriMix 2-mix : Dataset to train model
SI-SNR (Scale Invariant Signal to Noise Ratio) : measures separation quality, so higher is the better

Baseline - First Working Version

Outputs 2 separated voices from mixed input 

**Phase - 2: Compression (Making it Samsung friendly)**

Goal: Reduce model size to <5M parameters
