### Work in Progress: These guidelines have been established to ensure that all views within the Concerto 2 Panel follow consistent conventions.  Look below for markup samples and general pointers about the way the Concerto 2 user interface is designed.

***

# Primary Interface Patterns

## Content Cells
The primary UI construct for views in the Concerto 2 Panel is the **content cell**.  The main stylesheet attributes for these content cells are defined in `app/assets/stylesheets/application/layout/contentcell.scss.erb`.  The main element to create the content cell is a `<section>` tag with CSS class `C`.

Here's an example of some markup that creates a content cell with a sidebar:

    <section class="C">
      <header>  # creates a gray header that can store all kinds of things, including the title of the cell
        Header Text Goes Here
      </header>
      <div class="C-cont"> 
        <article>  # this is where the main content in the right, much larger column will be located
          Content for page goes here
        </article>
        
        <aside>  # this is for the optional sidebar that appears as the left, smaller column
          <div class="form-stacked">  # this is a general div used for a stacked form in the sidebar
            Inset form in sidebar is located here
          </div>
        </aside>
        <div class="clear"></div>  # this is used to clear the two floated columns
      </div>
    </section>

And here's a variant that only has one large content column and no left sidebar:

    <section class="C no">  # add the CSS class 'no' to the content cell 
                            # to adjust spacing to account for a lack of sidebar
      <header>
        Header Text Goes Here
      </header>
      <div class="C-cont"> 
        <article>
          Content for page goes here
        </article>

        <div class="clear"></div>  # this is used to clear the two floated columns
      </div>
    </section>

## Top Bar
The Top Bar is the global navigation within the Concerto 2 Panel.  All major parts of the application are linked through this navigation bar, which floats at the top of every page.

***

# Specific Views

## Browse Content
Browse Content is the interface for finding and viewing all content in the Concerto 2 Panel.  This interface is designed to be fast and flexible.

## Basic View + Edit Pages
All basic pages for CRUD operations (Create, Read, Update, Delete) follow a similar layout within the Panel.
 
* Only use the light blue left sidebar for presenting information, action buttons, and inline edit forms that you want to present on the same page as something that appears in the main content area to the right of the screen.  **Never use the sidebar for navigational elements other than action buttons (for example, don't put a vertical tab menu in the sidebar!).  Instead of placing navigation in the sidebar, use horizontal tabs like you see on the Browse Content pages for listing out sub-feeds.**