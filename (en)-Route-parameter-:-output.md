They are four trait scripts: View, Json, File and Text.

These scripts are the final step after the route controller finishs its process and they will return the data (if there is any) to the client in some form.
- **`View`** returns a HTML template.
- **`Json`** returns a JSON.
- **`File`** return the raw file, like an image, a CSS, JS, or any other file. It can be downloadable or printed the screen.
- **`Text`** returns plain text, good for CLI returning results.