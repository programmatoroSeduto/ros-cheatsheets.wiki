# ROS1 Templates

If you have to quickly set up a node, and you don't want to waste your time in writing "init_node" then "spin" then "main" then ... here are some ready-to-use snippets.

## A bit of philosophy

- a ROS node just implements a architectural element or an interface
- the functionalities should be implemented in a separated library, *and not in the node itself* unless the node hasn't a very peculiar role in the project
- in each package, there should be at least two levels of implemetetion: the one of the nodes (the uppermost part of the package, implementint topics, services and actions), and the one of the libraries ("low level" implementation of the functionalities beneath the interfaces)

# ROSCPP node blueprint

```cpp

```

## ROSCPP class-node blueprint

```cpp

```

## ROSCPP Simple publisher

```cpp

```

## ROSCPP Simple subscriber

```cpp

```

## ROSCPP Simple service

```cpp

```

## ROSCPP Simple client

```cpp

```

# ROSPY node blueprint

```python

```

## ROSPY class-node blueprint

```python

```

## ROSPY Simple publisher

```python

```

## ROSPY Simple subscriber

```python

```

## ROSPY Simple service

```python

```

## ROSPY Simple client

```python

```

