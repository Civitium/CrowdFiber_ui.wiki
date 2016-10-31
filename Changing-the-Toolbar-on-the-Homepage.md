# Intro
Start with the default template for the toolbar located [Here](https://github.com/Civitium/CrowdFiber_ui/blob/master/front_page_toolbar.liquid.html)

The template has 4 major components: Address Search Box, Zone Progress, Social Sharing links and the acknowledgment Image and Text. I'll break down the code of each section and provide a few common examples of user requests we've had.

# Sections
## Address Search Box

Currently the address search box is generated server side. You can insert the address Search Box anywhere within the template using the tag: {{search_by_address}} Today, we are going to Edit to the Template to add the Text Start Here above the Search Address Box

### Starting Code

Here is the default code section within the Crowd Fiber Product: 

    <div id="alert_placeholder"></div>
    <div>
      {{search_by_address}}
    </div>

We are going to add "Start Here" Above the Search Address Box: 
    
    Start Here
    <div id="alert_placeholder"></div>
    <div>
      {{search_by_address}}
    </div>

Result: 
![Result](http://i.imgur.com/PqTQAWT.png)

That's not exactly what we are looking for, I'd like to center the text over the fields and make it larger. We will use the [Bootstrap 3 Type Alignment](http://getbootstrap.com/css/#type-alignment) CSS classes combined with an H3 element. 

    <h3 style="margin-top: 0px;"><p class="text-center">Start Here</p></h3>
    <div id="alert_placeholder"></div>
    <div>
      {{search_by_address}}
    </div>

Result: 
![Result](http://i.imgur.com/ahFf4be.png)

#### What are we doing?

First you will notice the H3 tag has a style applied: 

    <h3 style="margin-top: 0px;">

We do this because the Global Crowd Fiber Stylesheet adds a Margin of 20 Pixels to the top and 10Pixels to the H3 Element. By Defining the style in the tag we override the Crowd Fiber Default, pulling the text closer to the top of the [Well](http://getbootstrap.com/components/#wells). 

The second tag is the P. We are using the P tag with the Class text-center to insure cross browser rendering. 

    <p class="text-center">Start Here</p>

