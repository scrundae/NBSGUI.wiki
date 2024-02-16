Let's discover how we can create a basic user interface.
##
Create a frame in your class

`public Frame frame = new Frame();`

Now we have a frame. But it's empty right now.
##

You can customize your frames Title and Text in 2 different ways.

Way 1:

`public Frame frame = new Frame(qTitle : "Title text", qText : "Sample text");`

Way 2

`frame.Title = "Title text"; Frame.Text = "Sample Text";`
##
Perfect! Now our frame is customized!

Now, in your main function display it:

`frame.Show();`

In the parenthesis, there is a boolean that let's you choose if you would like to clear the screen:

`frame.Show(clear : true);`
##
And it's just that simple.
