## Requirements 
  - A directory for our examples
  - `juanito` installed
  - Use standard HTML5 tags like `header`, `footer`, `aside`, `nav`, `article`

## Example 1: Basic Structure

Follow this steps:

1. Open your terminal
2. Create a directory
   `mkdir mysite`
3. Create a file called `index.html` inside `mysite`
4. Create and edit a basic HTML5 structure like the example

    ```html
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
5. Save the file as `index.html`
6. In your terminal create the template based on your recently created `index.html` file using this command: `juanito -s mysite -d mytheme` 
7. Input your theme configuration and test your theme on WordPress

## Example 2: Creating a Menu

Using our base structure we are going to create a menu inside the `header` tag following this steps:

1. Edit `index.html` file
2. Add inside `header` this code:

    ```html
    <nav id="menu">
        <ul>
            <li><a href="">Home</a></li>
            <li><a href="">Page 1</a></li>
            <li><a href="">Page 2</a></li>
        </ul>
    </nav>
    ```
3. Now, add the attribute `data-menu="main"` on the `nav` tag

    ```html
    <nav id="menu" data-menu="main">
    ...
    </nav>
    ```
4. Save the file and execute `juanito` again like this: `juanito -s mysite -d mytheme` 

## Example 3: Creating a Sidebar

## Example 4: Adding some stylesheet and javascript files

## Example 5: The loop

## Example 6: Pages, Archives and Single files
