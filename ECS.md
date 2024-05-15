ECS is archetype based with SOA storage.\
Components and templates can be declared via code or data.

- Component is a unique pair of type and name, thus uint2 pos and uint2 size are different
components.\
Components are lazily created during template construction and it’s permitted to
have collisions like : uint2 pos, uint3 pos.

- Entity is just a collection of components, and basically it’s just an allocated space inside
archetype storage.\
The only way to create an entity is to create it via specifying it’s template.\
Entity is not used as a type and we have only an access to it’s components via systems or
queries instead.

- System is a free function that describes what components it want to access.\
ECS framework will call a system on each entity inside each archetype that has a set of the required components
each tick.

- Query is a free function that provides an access to every entity with required components or
to component of entity with EntityID.\
So it’s very same like system but it meant to be used to
access entity components outside.

- Events, well it’s events in their pure nature. Systems can be registered as event handlers and
they will be executed during the event handling .\
Events are broadcasted or unicasted to the entity via it’s entity id. By default event is sent asynchronously if it’s not asked to send it synchronously.

- Template is a set of components. It can be an extension of others templates. It’s used to
describe what components will have an entity. Entity cannot change it’s components but it’s
possible to recreate it with another template.

- Archetype is a unique set of the components. Thus if we have two templates A{uint health,
uint mana} and B{uint mana, uint health} they both will have the same Archetype.

## Declaration via data
Main approach of using Aster's ECS is to describe all templates and entities inside engine files.

```
//some template.ed

template @("name: template1") {
 test_float2:f2 = 33.0, 32
 test_float:f = 22.0
 test_str:t = "a"
}

template @("name: template2"){
 test_float2:f2 = 0.0, 66.0
 default_str:t = "default value"
}

template @("name: template3; extends: template1, template2"){
 test_str:t = "new_a"
 test_float3:f3 = 11.0, 11.0, 11.0
}
```

```
//inside some_level.ed

entity @("template3")
{
 test_str:t = "template3_string"
 test_float2:f2 = 12.0, 13.0
 test_float3:f3 = 3.0, 4.0, 5.0
}
```

Here an entity with template3 will be created with the following components:
```C++
float test_float = 22.0              //from template1
string default_str = "default value" //from template2
string test_str = "template3_string" //from entity init
float2 test_float2 = 12.0, 13.0      //from entity init
float3 test_float3 = 3.0, 4.0, 5.0   //from entity init
```

## Declaration via code
``` C++
TemplateComponentsMap template1Comps;
template1Comps["test_float2"] = float2{33.0f, 32.0f};
template1Comps["test_float"] = 22.0f;
template1Comps["test_str"] = string{"a"};

TemplateComponentsMap template2Comps;
template2Comps["test_float2"] = 0.0, 66.0;
template2Comps["default_str"] = string{"default value"};

TemplateComponentsMap template3Comps;
template3Comps["test_str"] = string{"new_a"};
template3Comps["test_float3"] = float3{11.0, 11.0, 11.0};

TemplateParentNames template3Parents = { "template1", "template2" };

ecs::Registry& registry = ecs::get_registry();
registry.addTemplate("template1", move(template1Comps));
registry.addTemplate("template2", move(template2Comps));
registry.addTemplate("template3", move(template3Comps), move(template3Parents));

...
ecs::EntityComponents init;
init["test_str"] = string{"template3_string"};
init["test_float2"] = float2{12.0, 13.0};
init["test_float3"] = float3{3.0, 4.0, 5.0};

ecs::get_registry().createEntity("template3", move(init));
```

## Types registration

To be able to use a custom type inside ECS Template it must be registered within the framework.\
Registration of the type requires to declare a Meta Type information in some cpp file.\
Declaration happens via macros:

``` C++
#define DECLARE_ECS_COMPONENT_BASE(type, type_name, type_manager, is_trivial, is_trivial_relocatable, ed_registration) \
    ed_registration\
    ecs::TypeMetaRegistration type ## _reg{ ecs::TypeMeta{ \
      .size = sizeof(type), \
      .typeId = ecs::CompileTypeId::from<type>(), \
      .typeName = type_name, \
      .manager = new type_manager, \
      .isTrivial = is_trivial, \
      .isTrivialRelocatable = is_trivial_relocatable }}
```

Here the type_manager is just a helper class that knows how to construct and destroy the type.

``` C++
class TypeManager
  {
    public:
      virtual
      void constructor(void* component) const = 0;

      virtual
      void constructor(void* __restrict__ component, const ed::Scope* __restrict__ engine_data) const {}

      virtual
      void constructor(void* __restrict__ component, const void* __restrict__ init_comp) const = 0;
      
      virtual
      void moveConstructor(void* __restrict__ component, void* __restrict__ init_comp) const = 0;

      virtual
      void destructor(void* component) const = 0;
 }
```

After registration it's possible to use the class within ECS and declare it inside engine data config like
``` C++
//inside cpp
class TestEDComponent
{
  public:
    TestEDComponent() = default;
    TestEDComponent(const ed::Scope* ed)
    {
      val = ed->getVariableOr<int>("val", -2);
    }

    int val = -1;
};

DECLARE_TRIVIAL_ECS_COMPONENT_WITH_NAME(TestEDComponent, "test_ed_component");

//inside some templates.ed
template @("fooTemplate") {
  customComponent: test_ed_component = {
    val:i = 5
  }
}
```

## Systems

```C++
//executed each tick on every entity with component [float test_float]
ECS_SYSTEM()
void some_system(const float& test_float)
{
}

ECS_DESCRIBE_QUERY(query_my_param, const float test_float);

void query_test()
{
  float testFloatVal = 0;
  query_my_param([&](const float v) {
    testFloatVal = v;
  });
}
```

## Events

Events declared on C++ side.
They can be broadcasted or unicasted to the entity directly.

``` C++
//declaration in cpp:

ECS_EVENT_BEGIN(MyEvent)
  ECS_EVENT_FIELD(int val)
ECS_EVENT_END()

//usage:
MyEvent evt;
evt.val = 6;
ecs::get_registry().broadcastEvent(std::move(evt));
//handling:

ECS_EVENT_SYSTEM()
void some_evt_system(const MyEvent& evt, const float& test_float)
{
  //executes on every entity with such component if it's a broadcast
  //or on the specific entity if it's unicast
}

ECS_EVENT_SYSTEM()
void some_evt_system(const MyEvent& evt)
{
  //executed once on event
}
```

Here ECS_SYSTEM and ECS_EVENT_SYSTEMS are basicly annotation which will be handled by codegen tool that uses **libClang** to generate a boilerplate code with systems registration.

```C++
  #define ECS_QUERY() [[clang::annotate("ecs_query")]]
  #define ECS_SYSTEM() [[clang::annotate("ecs_system")]]
  #define ECS_EVENT_SYSTEM() [[clang::annotate("ecs_event_system")]]
```

