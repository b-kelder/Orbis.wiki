- Generates random world with set dimensions:
    1. Starts with empty cells;
    2. Starts with empty cells;
    3. Generates height map;
    4. Decides sea level and fills lower regions with water;
    5. Create biomes based on height map;
    6. Generate the initial population.

- Environment units:
    - Continents (random polygon based on height map);
        - Biomes (random polygon);
            - Cells (octagon; holds modifiers based on biome; has values for food, population etc.; local resources).

- Simulates the history of this world for a set period of time:
    - a file with nice sentences that describe the history of the world.
	
- AI storyteller;
	
- AI personalities (Trump):
    - based on random and location;
    - queues decisions and actions;
    - decisions based on personality and location;
    - AI based on file vars, no classes needed.
		
- Pick random names etc. from files (CSV, TXT, whatever);
	
- Wars based on dice rolls with modifiers (offensive, defensive bonuses, border terrain, technology);
    - Wars divided into several steps (battles, sieges).
	
- All AI make decisions at the same time (threaded), then the outcomes are calculated before the next step happens;
	
- Population growth is based on food, technology, space;
	
- Basic trade and wealth:
    - Trade food for wealth if you have a surplus (usually);
    - Wealth represents production, GDP, whatever and influences war modifiers.
	
- Nice to haves:
    - advanced trade Trade is based on cell resources, materials, technology, neighbours;
    - Resources are categories of resources or specific important materials like coal;
    - Production;
    - Ideology (communism, capitalism);
    - event system (influences all modifiers);
    - voice acted announcer (maybe text to speech);
    - original orchestral soundtrack;