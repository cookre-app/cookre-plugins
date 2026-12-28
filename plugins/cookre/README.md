# Cook:RE

Connect your assistant to the recipes you keep in [Cook:RE](https://www.cookre.app), the iPhone
recipe app. Ask about a dish you've saved, change it in conversation, and find the result in the
app.

## What you can ask

- "Find my chili recipe and tell me the amounts for half a batch."
- "Make my snickerdoodles dairy-free."
- "Which of my recipes use corn?"
- "Add this recipe to Cook:RE", followed by its text.
- "Put my lemon pudding cake in a new Desserts collection."

The assistant can search and read your recipes, add new ones from text, edit ingredients and steps,
and organize recipes into collections. It can't delete a recipe, or import one from a link or a
photo. Do those in the app.

## What you need

- The [Cook:RE app](https://www.cookre.app) on an iPhone, with Cook:RE Unlimited, a paid upgrade.
- A computer for the setup.

## Connect your library

Installing the plugin doesn't link your recipes. You do that once:

1. Connect Cook:RE from your assistant. A Cook:RE page opens with a code.
2. On your iPhone, scan the page's QR code, or open Cook:RE, go to Preferences, then Assistant, and
   enter the code.
3. Check that the name shown is your assistant, then link it.

The [setup guide](https://www.cookre.app/docs/assistant-setup) has the details. Connecting an
assistant is an experimental feature, and Cook:RE links one assistant at a time.

## How changes are saved

- Edits to ingredients and steps are saved at once. Each is a revision you can undo from the
  recipe's History in the app.
- A recipe the assistant adds can be deleted in the app.
- Collection changes are shown to you first and made only after you agree. They aren't in a
  recipe's History; ask the assistant to put things back.

## Privacy

The plugin connects only to Cook:RE's server, `api.cookre.app`. While an assistant is connected,
Cook:RE keeps a copy of your recipes there so the assistant can read and edit them. When the
assistant adds or edits a recipe, the server may send its text to an AI model provider to work out
the ingredients and steps. Disconnecting your last assistant, in Preferences, then Assistant,
deletes the copy on Cook:RE's server. See the
[privacy policy](https://www.cookre.app/privacy) and [terms](https://www.cookre.app/terms).

## Help

Send a question or a problem through [Cook:RE support](https://www.cookre.app/support).
