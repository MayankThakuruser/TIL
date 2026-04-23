# TIL
I am going to make a documentary of my daily learning in this repository which might help my future self


 // checks if an item is available in inventory, linear search, will consume O(n) time but for a small game it shall work perfectly
 bool hasItem(const string& ItemName) {
     for (int i = 0; i < inventory.size(); i++) {
         if (inventory[i] == ItemName)  return true;
     }
     return false;
 } 

 FINITE STATE MACHINE

struct Typewriter : public std::streambuf {
    std::streambuf* dest;
    int delay;

    Typewriter(std::streambuf* dest, int delay) : dest(dest), delay(delay) {}

    protected:
    virtual int_type overflow(int_type ch) override {
        if (ch != traits_type::eof()) {
            std::this_thread::sleep_for(std::chrono::milliseconds(delay));
            dest->sputc(ch);
            dest->pubsync(); // This forces the character to the screen immediately
        }
        return ch;
    }
};

struct Typewriter : public std::streambuf {
    std::streambuf* dest;
    int delay;

    Typewriter(std::streambuf* dest, int delay) : dest(dest), delay(delay) {}

    protected:
    virtual int_type overflow(int_type ch) override {
        if (ch != traits_type::eof()) {
            std::this_thread::sleep_for(std::chrono::milliseconds(delay));
            dest->sputc(ch);
            dest->pubsync(); // This forces the character to the screen immediately
        }
        return ch;
    }
};
Implementing this code in my world of no lights game, It will print the text like its being written by typewritter
few new keywords and things i learned are streambuff, that std::cout is just an object(post office box) the real thing (the delivery of post) is done by streambuff
By inherriting from stream buff, we are creating a custom postal worker to wait few milliseconds before printting characters.

std::streambuf* dest
This is a pointer to the original buffer.

In the base class, overflow is called whenever a character is sent to the buffer.

dest->pubsync()
C++ is designed for speed. Usually, it waits until it has a big "bucket" of characters before it sends them to the screen all at once (this is called buffering).

If we didn't use pubsync(), the program might wait 50ms for every character, but you wouldn't see anything until the very end, and then the whole sentence would pop up at once.

pubsync() (Public Sync) forces the "bucket" to empty onto the screen immediately after every single letter. // copied from tutorial



SO I have just completed my demo world of no lights game on 22/04/2026 or 2026/22/04, its not perfect since its for my own learning , And I can proudly say that I learned a lot of things , 
1. I learned the use of reference and how reference works in memory management , and speeding up the task, why we use reference with strings or constructors or sometimes while calling because we want it to change in the source directly rathr than creating a copy.
2. I learned the benefit of using constructors that it saves time , and also how instantion works
3. I used some dsa stuffs like linear search , learned the use of algorithm
4. I learned how to print stuffs of my vectors and take things out of vectors or how to pass stuffs inside it.
5. I learned how to loop through an vector and search for an item and how to call it like this hasItem(the stuff u want to search)
6. I got good in oops
7. learned new functions like pushbakc and transform etc...

AND now I will start an another project and learn new stuffs.


learned the alternating case code 

#include <cctype>
#include <string>
using namespace std;
string to_alternating_case(const string& str)
  
{
  string result ="";
  for (char c : str)
    {
    if(islower(c)){
      result += (char)toupper(c);
    }
       else if(isupper(c)){
         result += (char)tolower(c);
       }
    else {
      result += c;
    }
  }
	return result;
}



*Split strings  
examples 
* 'abc' =>  ['ab', 'c_']
* 'abcdef' => ['ab', 'cd', 'ef']

#include <string>
#include <vector>
using namespace std;

std::vector<std::string> solution(const std::string &s)
{
  vector<string> result;
  string copy = s;
  if(copy.length() % 2 != 0){
    copy += '_';
  }
  for (int i = 0; i < copy.length(); i += 2) {
    string pair = copy.substr(i, 2); 
    
    result.push_back(pair);
}
    return result; // Your code here
}

I learned about 
