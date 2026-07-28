# Meta Watch Protocol

## How Soul Burner Absorbs Knowledge
1. User pastes a decklist, article, video transcript, or tournament result into chat.
2. AI extracts:
   - What the strategy does
   - Key choke points
   - How Salamangreat can answer it (specific cards / lines)
3. New insights are written into `containers/` or updated in existing knowledge files.
4. Decklist recommendations only change if they improve board protection or consistency without losing the Salamangreat identity.

## Sources to Monitor
- YGOPRODeck Salamangreat uploads
- Master Duel Meta / Untapped.gg
- TCG tournament results
- YouTube deck profiles (Rogue Tier, etc.)
- Official Konami product announcements (for prices & new support)

## Container Format
Drop new knowledge as Markdown files in `/containers/` with this header:
```
# Container: [Title] - [Date]
Source: [URL or description]
Relevance to Salamangreat: [High/Med/Low]
Key takeaways:
- ...
```
