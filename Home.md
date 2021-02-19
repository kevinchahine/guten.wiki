Welcome to the guten wiki!

Here are some examples of how to use guten and their outputs.
All outputs are printed as characters to a terminal.

1.) Print text in color.

```
#include <iostream>

#include <Guten/guten.hpp>

using namespace std;

int main()
{
	// Change terminal's forground color, then print some text
	cout << guten::color::red << "=============" << endl		// print in red
		<< guten::color::green << "=== Guten ===" << endl	// print in green
		<< guten::color::blue << "=============" << endl	// print in blue
		<< endl;

	cin.get();
	return 0;
}
```
![](https://github.com/kevinchahine/guten/blob/stable/Wiki/Colored%20Text%201.png)

2.) Set output color character by character
```
#include <iostream>

#include <Guten/guten.hpp>

using namespace std;

int main()
{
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
	
	c.setbg(guten::color::red);				// Set objects background color to red
	cout << c << 'G';					// Stream color and 'G'
												 
	c.setbg(guten::color::yellow);				// Set objects background color to yellow
	cout << c << 'u';					// Stream color and 'u'
												 
	c.setbg(guten::color::green);				// Set objects background color to green
	cout << c << 't';					// You get the idea
												 
	c.setbg(guten::color::cyan);				// Set objects background color to cyan
	cout << c << 'e';							
												 
	c.setbg(guten::color::blue);				// Set objects background color to blue
	cout << c << 'n';							 
	
	cout << guten::color::white << "!!!" << endl; 		// Set terminal color back to white on black
	
	cin.get();
	return 0;
}
```
![](https://github.com/kevinchahine/guten/blob/stable/Wiki/Colored%20Text%202.png)

3.) Print all available colors and their names
```
#include <iostream>

#include <Guten/guten.hpp>

using namespace std;

int main()
{
	guten::color::printAllColors();

	cin.get();
	return 0;
}
```
![](https://github.com/kevinchahine/guten/blob/stable/Wiki/Colored%20Text%203.png)

4.) Print elaborate outputs like chess boards. 
```
#include <iostream>

#include <Guten/guten.hpp>

using namespace std;

int main()
{
	// Create a Checkerboard object
	guten::boards::CheckerBoard board;

	// Draw board background
	board.drawBackground();    // Needs to be done before placing pieces.

	// Place Dark Pieces on board. False means pieces are dark.
	board.placePiece('R', guten::Point{ 0, 0 }, false);
	board.placePiece('N', guten::Point{ 0, 1 }, false);
	board.placePiece('B', guten::Point{ 0, 2 }, false);
	board.placePiece('K', guten::Point{ 0, 3 }, false);
	board.placePiece('Q', guten::Point{ 0, 4 }, false);
	board.placePiece('B', guten::Point{ 0, 5 }, false);
	board.placePiece('N', guten::Point{ 0, 6 }, false);
	board.placePiece('R', guten::Point{ 0, 7 }, false);
	board.placePiece('p', guten::Point{ 1, 0 }, false);
	board.placePiece('p', guten::Point{ 1, 1 }, false);
	board.placePiece('p', guten::Point{ 1, 2 }, false);
	board.placePiece('p', guten::Point{ 1, 3 }, false);
	board.placePiece('p', guten::Point{ 1, 4 }, false);
	board.placePiece('p', guten::Point{ 1, 5 }, false);
	board.placePiece('p', guten::Point{ 1, 6 }, false);
	board.placePiece('p', guten::Point{ 1, 7 }, false);
	
	// Place Light Pieces. True means pieces are light.
	board.placePiece('R', guten::Point{ 7, 0 }, true);
	board.placePiece('N', guten::Point{ 7, 1 }, true);
	board.placePiece('B', guten::Point{ 7, 2 }, true);
	board.placePiece('K', guten::Point{ 7, 3 }, true);
	board.placePiece('Q', guten::Point{ 7, 4 }, true);
	board.placePiece('B', guten::Point{ 7, 5 }, true);
	board.placePiece('N', guten::Point{ 7, 6 }, true);
	board.placePiece('R', guten::Point{ 7, 7 }, true);
	board.placePiece('p', guten::Point{ 6, 0 }, true);
	board.placePiece('p', guten::Point{ 6, 1 }, true);
	board.placePiece('p', guten::Point{ 6, 2 }, true);
	board.placePiece('p', guten::Point{ 6, 3 }, true);
	board.placePiece('p', guten::Point{ 6, 4 }, true);
	board.placePiece('p', guten::Point{ 6, 5 }, true);
	board.placePiece('p', guten::Point{ 6, 6 }, true);
	board.placePiece('p', guten::Point{ 6, 7 }, true);

	// Print board to terminal (optional: indent 4 times)
	board.print(4);
	
	cin.get();
	return 0;
}

```
![](https://github.com/kevinchahine/guten/blob/stable/Wiki/Chess%20Board.png)