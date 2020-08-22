### StatefulWidgets
StatefulWidget은 두가지의 역할을 수행한다.    
1. StatelessWidget처럼 변하지 않는 값을 유지한다.    
2. 상태와 관련되어 있는 State 오브젝트를 생성한다.

State 오브젝트는 많은 역할을 수행한다.    
- 내부 상태를 추적
- Child Widget을 생성한다. (State.build)

~~~dart
class ItemCounter extends StatefulWidget {
final String name;
ItemCounter({this.name});
@override
_ItemCounterState createState() =>
_ItemCounterState();
}
~~~

https://medium.com/@JediPixels/beginning-flutter-widget-tree-and-element-tree-5e2ab953beef

StatefulWidget이 트리에서 교체된 경우 새 위젯은 동일한 유형(그리고 동일한 키를 가지고 있음), 해당 요소가 트리의 동일한 지점을 계속 가리키고 새 상태 저장 위젯을 참조하지만 관련 상태 오브젝트는 그대로 유지되고 재사용 됨