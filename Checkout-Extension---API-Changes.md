As part of the move from a single to multiple cards, we’ve made a few small breaking changes to the Checkout Interface API.

|          | **iOS**                                     | **Android**                           |
| -------- | ------------------------------------------- | ------------------------------------- |
| **From** | `checkout.setActiveCard(card)`              | `checkout.setActiveCard(card)`        |
| **To**   | `checkout.cardList().insert(card, at: 0)`   | `checkout.cardList().insert(card, 0)` |

|          | **iOS**                                     | **Android**                                 |
| -------- | ------------------------------------------- | ------------------------------------------- |
| **From** | `checkout.setActiveCard(nil)`               | `checkout.setActiveCard(null)`              |
| **To**   | `checkout.cardList().removeCardForKey(key)` | `checkout.cardList().removeCardForKey(key)` |

*Note:  A* `*key*` *is a unique identifier for a card that can be any comparable object (e.g. a string)*

|          | **iOS**                                     | **Android**                         |
| -------- | ------------------------------------------- | ----------------------------------- |
| **From** | `checkout.showActiveCard()`                 | `checkout.showActiveCard()`         |
| **To**   | `checkout.cardList().showTopCard()`         | `checkout.cardList().showTopCard()` |

|          | **iOS**                                     | **Android**                         |
| -------- | ------------------------------------------- | ----------------------------------- |
| **From** | `checkout.hideActiveCard()`                 | `checkout.hideActiveCard()`         |
| **To**   | `checkout.cardList().hideTopCard()`         | `checkout.cardList().hideTopCard()` |






