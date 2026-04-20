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
