## Example 1: Basic Structure

### Requirements 
  - A `index.html` file inside a directory. (ex. site/index.html)
  - `juanito` installed

### Process

  1. Open your terminal
  2. Create a directory
     `mkdir mysite`
  3. Create a file called `index.html` inside `mysite`
  4. Create and edit a basic HTML5 structure like the example
  ```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Juanito Example</title>
</head>
<body>
    
    <header>
        This is the header
    </header>

    <section id="content">
        This is the content
    </section>

    <footer>
        This is the footer
    </footer>
    
</body>
</html>
  ```
    Consider to use tags like `header`, `section` and `footer`. Juanito use this tags in order to recognize and organize the template.
  5. Save the file
  6. In your terminal create the template based on your recently created `index.html` file
  `juanito -s mysite -d mytheme` 
  7. Input your theme configuration and test your theme on Wordpress

## Example 2: Creating a Menu

## Example 3: Creating a Sidebar

## Example 4: Adding some stylesheet and javascript files

## Example 5: The loop

## Example 6: Pages, Archives and Single files
