# Commands
## !deck  
Returns information about the currently active (selected) deck.  
Arena: `Current arena run ({class}): {win-loss}, DeckList: {url}` [url not yet implemented]  
Constructed: `Currently using "{deckname}", Winrate: {win%} ({win-loss}), Decklist: {url}`  

## !alldecks
Returns a list of decks tagged with "TwitchPlugin":  
`{deckname1}: {url1}, {deckname2}: {url2}, ...`  
To add a deck to this list right-click a deck in HDT and add the "TwitchPlugin" tag via "QUICK SET TAG"  

## !stats {total|week|season|total}
Returns information about your stats for the given timeframe:  
`Played {#games} games with {#used decks} decks. Total stats: {win-loss}`  

## !arena {total|week|season|total}
Returns information about your best arena run for the given timeframe:  
`Best arena run {timeframe}: {win-loss} with {classes}`  

## !bestdeck {total|week|season|total}
Returns your best constructed deck (highest winrate) for the given timeframe:  
`Best deck {timeframe}: "{deckname}", Winrate: {win%} ({win-loss}), Decklist: {url}`  

## !mostplayed {today|week|season|total}
Returns your most played deck (highest number of games) for the given timeframe:  
`Most played deck {timeframe}: "{deckname}", Winrate: {win%} ({win-loss}), Decklist: {url}`

## !hdt
Returns download link for HDT
