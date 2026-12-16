//Celsius to Fahrenheit//

#include <iostream>
using namespace std;

int main()
{
    float c, f;
    cout << "Enter the celcies: ";
    cin >> c;
    f = (c*9/5)+32;
    cout << "Fahrenheit = " << f;
}

//Simple Interest//

#include <iostream>
using namespace std;

int main()
{
    float p, r, t, si;
    cout << "Enter the price: ";
    cin >> p;
    cout << "Enter the rate: ";
    cin >> r;
    cout << "Enter the Time: ";
    cin >> t;
    si = p*r*t/100;
    cout << "Simple Interest = " << si;
}

//Total and Percentage of Five Subjects//

#include <iostream>
using namespace std;
int main()
{
    int a,b,c,d,e,total;
    cout << "Enter the 5 Subject Value"<< endl;
    cin >> a >> b >> c >> d >> e;
    total = a+b+c+d+e;
    cout << "Total = " << total << endl;
    cout << "Percentage = " << total/5.0;
}

//Assignment Operators//

#include <iostream>
using namespace std;

int main()
{
    int a = 10;
    cout << a << endl;
    cout << (a+=5) << endl;
    cout << (a-=3) << endl;
    cout << (a*=2) << endl;
    cout << (a/=4) << endl;
    cout << (a%=3) << endl;

}

//Last Two Digits//

#include <iostream>
using namespace std;

int main()
{
    int n;
    cout << "Enter the Value of n: ";
    cin >> n;
    cout << "Last two digits = " << n%100;
}
