End of Term 1 Demos:  
Show the walking skeleton working end to end:  
- Record a real Colonist game with the collector  
- Game engine replays and validates the recording  
- Website loads the game and scrubs through it turn by turn  
- Bot benchmark: Monte Carlo bot vs. random bot  

Stretch:  
- Opening placement ranking  

Anything beyond this is out of scope (API, accounts, training, move grading). These are Phase 2.  

Decisions:  
- No API for the demo. The engine exports a replay JSON file and the website loads it by drag and drop  
- The replay JSON format is agreed and documented in docs first, since both engine and website depend on it  
- Everything we demo is merged to main  

Sprint Goals:  
- Collector → engine → website working on a real game  
- All repos merged to main  
- Demo, slides, and Q&A prep ready  

Ownership:  
Caleb: engine branch merges, collector merge, replay format, engine export (stretch: opening ranking)  
Ryan: bot benchmark, functional spec update, slides + demo script, terminology sheet + Q&A  
Emmett: website merge to main, file upload, timeline on real game events  
Noah: website error states, backup recording of the demo  
Everyone: record 2+ Colonist games each  

Full task list with owners and "done when" checklists: [Nov 24 Issues](Nov%2024%20Issues.md)  
Each task gets posted as a GitHub issue with one owner (from the 11/23 retro).  

Timeline:  
(Nov 24 - Nov 26)  
Engine branches merged, collector merged  
Replay JSON format agreed  
Website merged to main  
Start recording games  

(Check in Wed, Nov 26)  
Can a real recording be loaded and shown on the website?  

(Nov 27 - Nov 30)  
Engine export working on real recordings  
Website file upload working  

(Dec 1 - Dec 3)  
Timeline on real game events, error states  
Bot benchmark results  
Functional spec update  

(Dec 4)  
Retrospective  

(Feature freeze ~3 days before demo)  
Slides, demo script, terminology sheet  
Backup recording  
Full team rehearsal  

(After demo)  
End of term retrospective  
Plan Phase 2 (move review, practice mode, API)  
