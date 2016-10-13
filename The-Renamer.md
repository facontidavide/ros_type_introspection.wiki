###Or... "Key-value done right"

Who is familiar with ROS and common ROS Message Types should know one of
its most common (and mybe questionable) design patterns: to use a 
string field as identifier of a message. 

Think again about [sensor_msgs::JointState](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/JointState.html).

It uses the field "name" to assign an identifier to a specific index in the other
arrays (position, velocity, effort).
This means of course that you have to serialize, deserialize and compare 
these strings in every single message...

Let's pretend this is not a problem.

What does really bother me from the point of view of __ros_type_introspection__
is that its output is order-dependant, while the Key-Value approach in ROS
is orther-independant.

Let's take a look to an example similar to the one we saw in [the deserializer|The-Deserializer]:

What if the order of the identifiers is shuffled in the next message?

What if another message contains only the a single JointState with __JointState.name.0 = second_joint__?

```
// first message
JointState.header.seq >> 1234
JointState.header.stamp >> 2000.00
JointState.header.frame_id >> base_frame

JointState.position.0 >> 11
JointState.velocity.0 >> 21
JointState.effort.0 >> 31
JointState.name.0 >> first_joint

JointState.position.1 >> 12
JointState.velocity.1 >> 22
JointState.effort.1 >> 32
JointState.name.1 >> second_joint


//second message
JointState.header.seq >> 1235
JointState.header.stamp >> 2001.00
JointState.header.frame_id >> base_frame

JointState.position.0 >> 13
JointState.velocity.0 >> 23
JointState.effort.0 >> 33
JointState.name.0 >> second_joint

```

If you have ever tried to make any sense of type such as [tf](http://wiki.ros.org/tf)
or [tf2](http://wiki.ros.org/tf2) in __rqt_plot__, you know what I am talking about.

The order in the array become completely irrelevant and data from different 
Transformation Frames will get mixed together.

What I ideally want in the JointState example is:

```
// first message
JointState.header.seq >> 1234
JointState.header.stamp >> 2000.00
JointState.header.frame_id >> base_frame

JointState.first_joint.position >> 11
JointState.first_joint.velocity >> 21
JointState.first_joint.effort >> 31

JointState.second_joint.position >> 12
JointState.second_joint.velocity >> 22
JointState.second_joint.effort >> 32



//second message
JointState.header.seq >> 1235
JointState.header.stamp >> 2001.00
JointState.header.frame_id >> base_frame

JointState.second_joint.position >> 13
JointState.second_joint.velocity >> 23
JointState.second_joint.effort >> 33

```

This can be achieved using the function:

```c++
  void applyNameTransform(const std::vector<SubstitutionRule> &rules,
                          ROSTypeFlat* container);                      
```   

where
```c++
  typedef struct {
      std::vector<SString> pattern;
      std::vector<SString> alias;
      std::vector<SString> substitution;
  } SubstitutionRule;                        
```                        

This funtion will use a set of rule to fill the vector 
__ROSTypeFlat::renamed_value__ using the data contained in __ROSTypeFlat::value__
and __ROSTypeFlat::name_id__.


The rules used to perform the remapping in the JointState example are:


```c++
    std::vector<SubstitutionRule> rules;

    rules.push_back( 
             SubstitutionRule( "position.#", "name.#", "#.position" ));
    rules.push_back( 
             SubstitutionRule( "velocity.#", "name.#", "#.velocity" ));  
    rules.push_back( 
             SubstitutionRule( "effort.#", "name.#", "#.effort" ));
```


