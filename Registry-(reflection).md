# The Reflection System
formerly named: The Registry

### Registering Class and properties

```c++

//First off we need to  include the registry header from the engine
//NOTE: this could differ from user to user but the file is named: registry.h and located in Runtime/include/
#include<registry.h>


// Just a simple dummy struct (but there is also support for classes)


struct Dummy {
    float data = 2.3f;
};


int main() {

    //Initialize the registry;
    catos::Registry registry;

    // Also create an instance to use later
    Dummy dum;
    dum.data = 2.4f; //change this so that we can later check it

    // here we both register the class and its field/property
    auto& field = registry.register_class<Dummy>()
            .property("data", &Dummy::data); // NAME | member pointer

    catos::Property* data = field.get_property("data");
    
    
    float test = *((float*) data->get_value(&dum));
    
    // now test should be equal to 2.4f!

    return 0;
}


```



