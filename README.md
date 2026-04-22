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
