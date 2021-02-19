Welcome to the guten wiki!

Here are some examples of how to use guten and their outputs.

1.) Colored text.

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
}```

![](https://github.com/kevinchahine/guten/blob/stable/Wiki/Colored%20Text.png)