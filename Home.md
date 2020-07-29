Welcome to the c- wiki!
写文章
某c++面试题解答（一）
后山凉
后山凉
5 人赞同了该文章
5.7 号修改 question1数学方面不严密评论区有人已指出错误，但尚未改正，仅供参考

主要修正map[ ]的用法，对该用法理解还是不够透彻，最近在阅读effective stl时突然发现其中还是有些学问的，改动内容已修改



question1：举例：根据直线表达式Ax + By + C = 0， 写一个Line类，需要提供一个函数能够判断两个Line对象代表的直线是否重合。垂直呢?

#include <iostream>
#include <cmath>
const float float_error = 0.00001;

bool isequal(double d1, double d2){
    double c = fabs(d1 - d2);
    return c < 0.000001;
}

class Line{
    public:
        Line(double x, double y, double z)
            : _x(x), _y(y), _z(z)
            {}
        Line(const Line& line){
            _x = line._x;
            _y = line._y;
            _z = line._z;
        }
        Line& operator=(const Line& line){
            _x = line._x;
            _y = line._y;
            _z = line._z;
            return *this;
        }
        bool operator==(const Line& line){
            double k1 = (_x) / (_y);
            double k2 = (line._x) / (line._y);
            double b1 = (_z) / (_y);
            double b2 = (line._z) / (line._y); 
            return isequal(k1, k2) && (isequal(b1, b2)); 
        }
        bool isvertical(const Line& line){
            if((_x == 0 && line._y == 0 && _y != 0 && line._x != 0) || 
                (_y == 0 && line._x == 0 && _x != 0 && line._y != 0)){
                    return true;
                }
            if(isequal((line._x * _y), -1 * (line._y * _x))){
                return true;
            }
            return false;
        }
    private:
        double _x = 0;
        double _y = 0;
        double _z = 0;
};
很简单的写法，有错误欢迎指正

question2: vector::resize/reserve的应用

这个问题了解过vector基本原理的挺容易回答上来，如果是空间增大vector::resize()开辟空间并初始化新开辟空间元素为0，对应函数vector::size( )显示具体当前vector中元素，在开发环境中进行测试，这里我们故意访问一个没有申请过的位置

#include <iostream>
#include <vector>
using namespace std;

int main(){
    vector<int> v;
    
    v.resize(2);
    cout << v.at(1) << endl;
    cout << "v.size():  " << v.size() << endl;
    cout << v[3] << endl;
    cout << v.at(3);
    return 0;
}
输出为：

0

v.size(): 2

0

terminate called after throwing an instance of 'std::out_of_range'

what(): vector::_M_range_check: __n (which is 3) >= this->size() (which is 2)

新开辟的空间可以正常访问元素值为0，访问未申请位置的区域会抛出异常

这里注意在进行测试时只能使用.at(index)来测试，因为其有类型安全检查功能，若越界

会抛出异常，而通过重载的[index]来访问则不会,

现在来测试一下reserve

#include <iostream>
#include <vector>
using namespace std;

int main(){
    vector<int> v;
    
    v.reserve(2);
    cout << "v.size():  " << v.size() << endl;
    cout << "v.capacity(): " << v.capacity() << endl;
    cout << v.at(1) << endl;
    cout << v[3] << endl;
    cout << v.at(3);
    return 0;
}
输出：

v.size(): 0

v.capacity(): 2

terminate called after throwing an instance of 'std::out_of_range'

what(): vector::_M_range_check: __n (which is 1) >= this->size() (which is 0)

这里在访问v.at(1)时异常终止了函数说明reserve过的地方还没有初始化过，只是申请了空间这时候v.capacity( ) = 2 而v.size( ) 还为零

结论：

v.resize( )进行初始化其相应的size( )会进行修改，resize( )的空间可以访问，而reserve 只进行申请而不进行初始化其申请的空间不可访问

question3：map[ ]的用法及循环删除元素

问题考察点在[ ]根据key返回value，以及map: :operator[ ] 与其他容器不同的问题，map: :operator[ ]与 vector 或者 deque 的 operator[ ]无关，他的设计目的为提供“添加和更新的功能”也就是说对于 map<K, V> my_map; 当m[K] = v; 当k存在与映射表中时我们会修改其关联的值为新的v，如果没有他则被加入，具体工作方式为：

因为operator[ ]要返回一个已有值对象的引用，如果发现k不在映射表中时，就压根没有这个值对象，这种情况下它就使用其默认构造函数构造一个新的对象然后operator[ ]就能返回一个指向新对象的引用，从而对其进行赋值操作，这时候就相当于新添加了一对键值对

删除元素时的迭代器失效问题

#include <iostream>
#include <map>

using namespace std;

int main(){
    map<int, string>mymap{{1, "sala"}, {2, "disi"}, {3, "xiaoming"}};
    cout << mymap[1] << endl;
    cout << mymap.size() << endl;
    for(auto it = begin(mymap); it != end(mymap);){
        it = mymap.erase(it);
    }
    cout << mymap.size() << endl;
    return 0;
}
question4：map/set使用自定义struct 作为key

考察点在set或者map中用自定义类型时需要自定义比较方式

示例：

方法一：自定义仿函数，创建set时候传参进去

#include <iostream>
#include <set>

using namespace std;
class Date
{
public:
    Date(int _mounth, int _day)
        : mounth(_mounth), day(_day)
    {
    } 
    int mounth;  
    int day;
};
 
class DateComp
{
public:
    bool operator()(const Date& left, const Date& right)
    {
        return left.mounth < right.mounth
            || (left.mounth == right.mounth && left.day < right.day);
    }
};
int main(){
    std::set<Date, DateComp> Date_set;
    Date Date_a(3, 9);
    Date Date_b(3, 8);
    Date Date_c(1, 2);
    Date_set.insert(Date_a);
    Date_set.insert(Date_b);
    Date_set.insert(Date_c);
    cout << Date_set.size() << endl;
    for(auto it = begin(Date_set);
        it != end(Date_set); ++it){
            cout << "mounth: " << it->mounth << " day: " << it->day << endl;
        }
    return 0;
}
方法二：元素内部重载<

#include <iostream>
#include <set>

using namespace std;
class Date
{
public:
    Date(int _mounth, int _day)
        : mounth(_mounth), day(_day)
    {
    }
    /*bool operator < (const Date& date) const
    {
        return this->mounth < date.mounth
            || (this->mounth == date.mounth && this->day < date.day);
    }*/  
    int mounth;  
    int day;
};
int main(){
    std::set<Date, DateComp> Date_set;
    Date Date_a(3, 9);
    Date Date_b(3, 8);
    Date Date_c(1, 2);
    Date_set.insert(Date_a);
    Date_set.insert(Date_b);
    Date_set.insert(Date_c);
    cout << Date_set.size() << endl;
    for(auto it = begin(Date_set);
        it != end(Date_set); ++it){
            cout << "mounth: " << it->mounth << " day: " << it->day << endl;
        }
    return 0;
}


question5： unordered_map的rehash和load_factor

rehash和装载因子，装载因子为哈希表实际所存数据量和哈希表最大容量的比值，装载因子越大，发生hash冲突的概率越大，一般来说0.7到0.8较为平衡，不会浪费太多空间，哈希冲突概率也小

question6：快排非递归

#include <iostream>
#include <stack>

using namespace std;
void quick_sort(int* arr, int left, int right){
    stack<int> s;
    s.push(right);
    s.push(left);
    while(!s.empty()){
        left = s.top();
        s.pop();
        right = s.top();
        s.pop();
// -----------partition---------------
        int temp = arr[left];
        while(left < right){
            while(left < right && arr[right] >= temp){
                right--;
            }
            arr[left] = arr[right];
            while(left < right && arr[left] <= temp){
                left++;
            }
            arr[right] = arr[left];
        }
        arr[left] = temp;
// ------------partition----------------
        int pivod = left;
        if(left < pivod - 1){
            s.push(pivod - 1);
            s.push(left);
        }
        if(right > pivod + 1){
            s.push(right);
            s.push(pivod + 1);
        }
    }
}

int main(){
    int arr[] = {12, 33, 22, 45, 32};
    int len = sizeof(arr) / sizeof(arr[0]);
    quick_sort(arr, 0, len - 1);
    for(int i = 0; i < len; ++i){
        cout << arr[i] << ", ";
    }
    cout << '\n';
    return 0;
}
？？

这道把partition换到非递归的qsort里直接就好了

编辑于 05-07
C++
函数
C语言函数
​赞同 5​​10 条评论
​分享
​喜欢​收藏
​