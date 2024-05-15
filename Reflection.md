```
ECS_COMPONENT()
Component
{
  ECS_BODY(TransformComponent)
  ...
public:
  UPROPERTY()
  float fVar;

  UPROPERTY()
  string tVar;
}

...
Component comp;
const Class* sclass = comp.getClass();
const ClassField* field = sclass->getFieldsBegin();
const size_t fieldsCount = sclass->getFieldsCount();
```