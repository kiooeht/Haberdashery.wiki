`haberdashery <subcommand>`

### Subcommands
* `add <relicId>`
  * Attach a new relic to the current character.
  * Will first have you select what bone to relic will be attached too, then activate the [Attachment Editor](Editor-Controls) for the relic.
  * Only suggests relics the current character does not have attachments for.
* `edit <relicId>`
  * Edit the attachment of the given relic for the current character. See [Attachment Editor](Editor-Controls).
  * Only suggests relics the current character has attachments for.
  * If no relic ID is given, closes the attachment editor.
* `test [all|character|shared]`
  * Gives the player all relics that have attachment info defined for the current character.
  * `shared` gives only relics with shared, non-character specific attachments.
  * `character` gives only relics with specific attachments for the current character.
  * `all` gives gives both shared and character relics.
  * If none given, defaults to `all`.
* `debug`
  * Enables debug visuals for player and relic skeletons.
* `saveall`
  * Saves all attachment info for all characters.
* `reload`
  * Reloads all attachment info from file. Resets current attachments to their saved values.
* `config`
  * Edit Haberdashery config values.
