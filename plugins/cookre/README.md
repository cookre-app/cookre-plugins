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

## Other AI models that handle your recipes

Your assistant isn't the only AI involved. Cook:RE's server passes some recipe text to other AI
models, through a service called [OpenRouter](https://openrouter.ai):

- **When your assistant adds a recipe**, Muse Ember, a model made by Meta, reads the text and writes
  the structured ingredients and steps that Cook:RE saves and your assistant shows you. Jev, a model
  made by TypeSafe, settles details such as which ingredient a line means.
- **When your assistant edits a recipe**, Muse Ember may read the ingredients and steps to work out
  which ingredients each step uses.

OpenRouter sends Muse Ember requests to Meta, Microsoft Azure or Google, and Jev requests to
TypeSafe. Searching, reading and organizing recipes don't use these models.

## Privacy

The plugin connects only to Cook:RE's server, `api.cookre.app`. While an assistant is connected,
Cook:RE keeps a copy of your recipes there so the assistant can read and edit them. When the
assistant adds or edits a recipe, its text may also go to the AI models described above.
Disconnecting your last assistant, in Preferences, then Assistant, deletes the copy on Cook:RE's
server. See the
[privacy policy](https://www.cookre.app/privacy) and [terms](https://www.cookre.app/terms).

## Help

Send a question or a problem through [Cook:RE support](https://www.cookre.app/support).
