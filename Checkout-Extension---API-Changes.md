As part of the move from a single to multiple cards, we’ve made a few small breaking changes to the Checkout Interface API.

|          |                                       |
| -------- | ------------------------------------------- | 
| **From** | `checkout.setActiveCard(card)`              | 
| **To**   | `checkout.cardList().insert(card, at: 0)`   | 

|          |                                    | 
| -------- | ------------------------------------------- | 
| **From** | `checkout.setActiveCard(nil)`               | 
| **To**   | `checkout.cardList().removeCard(forKey: key)` | 

*Note:  A* `*key*` *is a unique identifier for a card that can be any comparable object (e.g. a string)*

|          |                                     | 
| -------- | ------------------------------------------- | 
| **From** | `checkout.showActiveCard()`                 | 
| **To**   | `checkout.cardList().showTopCard()`         | 

|          |                                      | 
| -------- | ------------------------------------------- | 
| **From** | `checkout.hideActiveCard()`                 | 
| **To**   | `checkout.cardList().hideTopCard()`         | 






