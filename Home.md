Welcome to the guten wiki!

Here are some examples of how to use guten and their outputs.

1.) Colored text.
`#include <iostream>

#include <Guten/guten.hpp>

using namespace std;

int main()
{
	cout << guten::color::red << "=============" << endl
		<< guten::color::green << "=== Guten ===" << endl
		<< guten::color::blue << "=============" << endl
		<< endl;

	cout << guten::color::red << 'C'
		<< guten::color::lightred << 'o'
		<< guten::color::yellow << 'l'
		<< guten::color::brown << 'o'
		<< guten::color::green << 'r'
		<< ' '
		<< guten::color::lightgreen << 'M'
		<< guten::color::cyan << 'e'
		<< ' '
		<< guten::color::lightcyan << 'w'
		<< guten::color::blue << 'i'
		<< guten::color::lightblue << 't'
		<< guten::color::magenta << 'h'
		<< ' ';

	guten::color::Color c;
	c.setfg(guten::color::white);

	c.setbg(guten::color::red);
	cout << c << 'G';

	c.setbg(guten::color::yellow);
	cout << c << 'u';

	c.setbg(guten::color::green);
	cout << c << 't';

	c.setbg(guten::color::cyan);
	cout << c << 'e';

	c.setbg(guten::color::blue);
	cout << c << 'n';

	cout << guten::color::white << "!!!" << endl;

	cin.get();
	return 0;
}`

![](https://github.com/kevinchahine/guten/blob/stable/Wiki/Colored%20Text.png)