1. Emergency Medical & First Aid (Tests Emergency Text Pack FTS5)
These test fast lexical and hybrid search against curated medical & survival manuals:

"How do you apply an improvised tourniquet safely?"
What to look for: Steps on placement (2–3 inches above wound, not over a joint), tightening with a windlass, and noting the time.
"What are the immediate steps for treating second-degree burns in the field?"
What to look for: Cooling with clean water (no ice), covering with sterile non-adherent dressing, and avoiding popping blisters.
"How do you perform CPR on an adult when no AED is available?"
What to look for: Compression rate (100–120 bpm), depth (2 inches), and 30:2 compression-to-breath ratio.
"What are the signs of severe hypothermia and how should rewarming be done?"
2. Water Purification & Field Survival (Tests Emergency Field Guides)
"How do you purify water using the SODIS (Solar Water Disinfection) method?"
What to look for: Clear PET bottles, 6 hours of full sun (or 2 days if cloudy), and UV/temperature mechanism.
"How can I construct an improvised bio-sand and charcoal water filter?"
What to look for: Layering (gravel 
→
→ coarse sand 
→
→ fine sand 
→
→ crushed activated charcoal).
"How do you build a debris hut shelter for cold weather insulation?"
"What are safe methods to make fire without matches or a lighter?"
3. Emergency Communications & Radio (Tests Emergency Signals)
"What are the standard international Morse code distress signals and how is SOS structured?"
What to look for: ... --- ... (three dots, three dashes, three dots without inter-letter spaces).
"What are the standard VHF emergency frequencies for marine and aviation distress?"
What to look for: Marine VHF Channel 16 (156.8 MHz), Aviation Emergency 121.5 MHz / 243.0 MHz.
"What is the phonetic alphabet and standard procedure for a MAYDAY call?"
4. General Encyclopedic & Science Knowledge (Tests Wikipedia ZIM Archives)
These verify that the local .zim archive (e.g., Simple English or Full Wikipedia) is being queried via the ZIM title/URL index:

"How does penicillin work to kill bacteria?"
What to look for: Mechanism of inhibiting bacterial cell wall synthesis (peptidoglycan cross-linking).
"Explain the process of photosynthesis and the Calvin cycle."
"How does an internal combustion four-stroke engine work?"
What to look for: Intake, Compression, Power, and Exhaust strokes.
"What caused the fall of the Western Roman Empire?"
5. Conceptual / Semantic Matching (Tests Multilingual E5 Vector Model & Reranker)
These test semantic vector similarity by asking questions that use completely different phrasing from the source documents (where basic keyword matching alone might miss):

"My drinking supply looks murky and could have parasites—what should I do?"
Tests: Semantic matching to water filtration and boiling/chlorination docs without using the word "purify" or "pathogen".
"Someone is shivering uncontrollably, slurring their words, and acting confused in freezing weather."
Tests: Semantic matching to the Hypothermia diagnosis and treatment section.
"How to tell someone far away that I need urgent rescue using a mirror or flashlight?"
Tests: Semantic matching to emergency optical signaling and Morse code.
6. What to Verify in the Standalone Chat UI
When testing these questions, check the following:

Citation Badges: Answers should include local citation pills (e.g., [Emergency Box: Wilderness Medicine §4] or [Wikipedia: Penicillin]).
Local Readers: Clicking a citation badge should open the local reader (emergency-text.html or wikipedia-reader.html) with SHA-256 verified text—without navigating to the live internet.
RAG Readiness Status: In the bottom right or settings, verify that the readiness indicators reflect Ready (Offline) with 0 network calls sent.