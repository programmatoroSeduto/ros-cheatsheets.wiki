# Initial Remarks

- I'm referring especially to the ROS1 simple node pattern, but if you need a class patter for the node, few updates are needed. 

## Naming Conventions - ROScpp nodes

- a topic name as a macro `TOPIC_???` replacing `???` with the uppercase name of the topic
- for queue size for one topic, `Q_SZ_???` replacing `???` with the uppercase name of the topic

# ✉️ ROS1 C++ topics

## Global Definitions

suppose you want to use the message `msg` inside the package `pkg`. The topic is simply `/top`; the NodeHandle object is `nh`. 

```c++
// include the message type (pkg::msg)
#include <pkg/msg.h>

// name of the topic and queue size
#define TOPIC_TOP "/top"
#define Q_SZ_TOP 1000
```

## open a publisher

Some remarks:

- the main call is `ros::Publisher p = nh.advertize<pkg::msg>( "topic", queue_sz )` which takes as input the type of the message, the topic (as `std::string`) and the queue size (usually 1000)

```c++
// define globally as pointer
ros::Publisher *pub_top;

// in the main function ... 
TLOG( "Creating publisher " << LOGSQUARE( TOPIC_TOP ) << "..." );
ros::Publisher tpub_top = nh.advertise<pkg::msg>( TOPIC_TOP, Q_SZ_TOP );
pub_top = &tpub_top;
TLOG( "Creating publisher " << LOGSQUARE( TOPIC_TOP ) << "... OK" );
```

### Use a publisher

the main call is `pub_topic->publish( m )` which simply publishes the message through the topic. 

```c++
pkg::msg m;

// fill in the message
// m.field = value;

pub_topic->publish( m );
// remember to use
// ros::spinOnce();
```

## open a subscriber

```c++
// define globally 
ros::Subscriber *sub_top;
pkg__msg last_msg; // a copy of the previously received message

// define the "callback"
void cbk_top( const pkg::msg::ConstPtr& pm )
{
	// save the last message
	last_msg = pm;
	
	// ...
}

// in main() define the interface
TLOG( "subscribing to the topic " << LOGSQUARE( TOPIC_TOP ) << "..." );
ros::Subscriber tsub_top = nh.subscribe( TOPIC_TOP, Q_SZ_TOP, cbk_top );
sub_top = &tsub_top;
TLOG( "subscribing to the topic " << LOGSQUARE( TOPIC_TOP ) << "... OK" );
```

### Open a subscriber with the callback in a class

let's say the class `my_class` contains the methods `cbk_top()` you want to use as callback. The syntax changes a bit:

```c++
TLOG( "subscribing to the topic " << LOGSQUARE( TOPIC_TOP ) << "..." );
ros::Subscriber tsub_top = nh.subscribe( TOPIC_TOP, Q_SZ_TOP, &my_class::cbk_top, &my_class );
sub_top = &tsub_top;
TLOG( "subscribing to the topic " << LOGSQUARE( TOPIC_TOP ) << "... OK" );
```

The function prototype is the same. 

# 🎰 ROS1 C++ services

## open a service

```c++

```

## open a client

```c++

```

# ⚙️ ROS1 C++ Actions

## Open a Action Service

```c++

```

## open a Action Client

```c++

```

# 💾 ROS1 C++ Parameter Server

## Load data in the parameter server

```c++

```

### Load data from Bash 

```bash

```

### Load data from Launch Files

```xml

```

## Delete data in the parameter server

```c++

```

## check if data exist

```c++

```

## read data from the parameter server

```c++

```