The index is used for sorting. Items can be added, removed and looked-up in constant low time.<br>
It is comparable to the set-class in the standard-library.
```cpp
Clusters::index<_item_t, _size_t=uint32_t, _group_size=10>
```

## Creation
To create an index You need to specify the item-type.<br>
With standard-settings Your index has 32 bit and a group-size of 10.
```cpp
Collections::index<int> index; // Integer-index
Collections::index<std::string> index; // String-index
Collections::index<int, uint64_t, 100> index; // Integer-index with 64 bit and a group-size of 100
```

## Access
You can access items by position or by look-up:
```cpp
int i=index[0]; // Returns the value of the item with a key of zero
int i=index.get_at(0); // Returns the first item in the index
bool found=index.contains(5); // Returns if the index contains the number 5
auto it=index.find(5); // Returns an iterator at number 5 if present
auto it=index.find(5, find_func::below_or_equal); // Returns an iterator at number 5 or below
auto count=index.get_count(); // Returns the number of items in the index
```

## Modification
When adding an item it gets inserted at the right position automatically.<br>
You can overwrite an existing item by using the set-function:
```cpp
bool added=index.add(5); // True
added=index.add(6); // True
added=index.add(5); // False - the item has existed already
index.set(5); // Overwrites the item or adds it if doesn't exist
bool removed=index.remove(5); // Remove number 5 (true)
removed=index.remove(4); // False - the item didn't exist
index.remove_at(0); // Remove item at position 0
index.clear(); // Remove all items
```

## Iteration
### Standard-Iteration
```cpp
for(auto i: index)
    std::cout<<i<<"\n"; // Print items to screen in correct order
```
### Reverse-Iteration
```cpp
for(auto it=index.rbegin(); it.has_current(); it.move_previous())
    std::cout<<*it<<"\n"; // Print items to the screen in correct reverse order
```
### Modifying while iterating
```cpp
for(auto it=index.begin(); it.has_current(); )
    {
    if(*it%2==0)
        {
        it.remove_current(); // Remove every even number
        continue;
        }
    it.move_next();
    }
```

## Benchmark
This is a comparison to the set-class in the standard-library.<br>
I've added 10'000'000 integers in a release-build with full optimization:
```cpp
int count=10'000'000;
Collections::index<int> index;
for(int i=0; i<count; i++)
    index.add(i);
std::set<int> set;
for(int i=0; i<count; i++)
    set.insert(i);
```

![set](https://user-images.githubusercontent.com/12587394/184486315-df08b26d-7418-47f5-a8c5-0508bb78e2bf.jpg)

The index has been 5 times faster and needed only about 30% memory!