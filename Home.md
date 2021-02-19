Welcome to the guten wiki!

Here are some examples of how to use guten and their outputs.

1.) Colored text.
`#include <iostream>

#include <Guten/guten.hpp>

using namespace std;

int main()
{
        // Change terminal's forground color, then print some text
	cout << guten::color::red << "=============" << endl	// print in red
		<< guten::color::green << "=== Guten ===" << endl	// print in green
		<< guten::color::blue << "=============" << endl	// print in blue
		<< endl;

	cout << guten::color::red << 'C'			// Set foreground color to red
		<< guten::color::lightred << 'o'		// Set foreground color to lightred
		<< guten::color::yellow << 'l'			// Set foreground color to yellow
		<< guten::color::brown << 'o'			// Set foreground color to brown
		<< guten::color::green << 'r'			// Set foreground color to green
		<< ' '
		<< guten::color::lightgreen << 'M'		// Set foreground color to lightgreen
		<< guten::color::cyan << 'e'			// Set foreground color to cyan
		<< ' '
		<< guten::color::lightcyan << 'w'		// Set foreground color to lightcyan
		<< guten::color::blue << 'i'			// Set foreground color to blue
		<< guten::color::lightblue << 't'		// Set foreground color to lightblue
		<< guten::color::magenta << 'h'			// Set foreground color to magenta
		<< ' ';

	// Create a Color object. When streamed, it will change the terminals color.
	guten::color::Color c;
	c.setfg(guten::color::white);				// Set objects foreground color to white

	c.setbg(guten::color::red);					// Set objects background color to red
	cout << c << 'G';							// Stream color and 'G'
												 
	c.setbg(guten::color::yellow);				// Set objects background color to yellow
	cout << c << 'u';							// Stream color and 'u'
												 
	c.setbg(guten::color::green);				// Set objects background color to green
	cout << c << 't';							// You get the idea
												 
	c.setbg(guten::color::cyan);				// Set objects background color to cyan
	cout << c << 'e';							
												 
	c.setbg(guten::color::blue);				// Set objects background color to blue
	cout << c << 'n';							 

	cout << guten::color::white << "!!!" << endl; // Set terminal color back to white on black

	cin.get();
	return 0;
}`

![](https://github.com/kevinchahine/guten/blob/stable/Wiki/Colored%20Text.png)