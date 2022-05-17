# Templated Policy-Based Design vs. Runtime Polymorphism
Object-oriented programming (OOP) provides a simple and easy-to-understand way to build a hierarchy of structures which utilize a common interface but may differ in their implementation. In C++, this is typically handled via virtual functions:
```c++
class Base {
  public:
    virtual void foo() = 0;
};

class DerivedA : public Base {
  public:
    void foo() override {
      std::cout << "foo() called from DerivedA!\n";
    }
};

class DerivedB : public Base {
  public:
    void foo() override {
      std::cout << "foo() called from DerivedB!\n";
    };
};
```

Because `DerivedA` and `DerivedB` are descendants of `Base`, we can use them interchangeably in any code that expects an object of type `Base`. Unfortunately, this sort of flexibility comes with a few costs:
* Because virtual functions are not known at compile time, it limits some of the optimizations that can be used, like inlining.
* There is an additional lookup operation associated with every call to a virtual function.

Though these costs seem like they should be quite small (and they typically are), a naïve polymorphic approach to computationally intensive problems is often disastrous for its performance.