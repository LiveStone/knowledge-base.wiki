EntityGraph

```java
EntityGraph<Order> graph = this.em.createEntityGraph(Order.class);
graph.addAttributeNodes("items");

Map<String, Object> hints = new HashMap<String, Object>();
hints.put("javax.persistence.loadgraph", graph);

this.em.find(Order.class, orderId, hints);
```

JPA view entity (no id required)

```java
@Immutable
@Entity
@Subselect("")
@Getter
@Setter
public class RequiredCourseUnitView {

    public static final String REQUIRED_COURSE_UNITS = "REQUIRED_COURSE_UNITS";

    @Column(name = "course_unit_id")
    private String courseUnitId;

    @EmbeddedId
    private UnitRefView unit;

}
```
