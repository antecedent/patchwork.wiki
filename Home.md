# Basic Functionality (currently being written)

Patchwork's functionality can be captured within the metaphor of **function redefinition**.

It enables the developer to produce behavior equivalent to having multiple (although not simultaneous) definitions of a function with the same name. This is, for instance, trivial in Python:

```python
# Initial definition
def notify_customers(msg):
    for cust in customers:
        telephony.send_text(cust.cellphone, msg)

# Results in a mass sending of text messages
notify_customers("Happy Holidays!")

# Required for the repeated definition
sent_messages = []

# Repeated definition
def notify_customers(msg):
    sent_messages.append(msg)

# No actual text messages involved in this call
notify_customers("Happy Holidays!")
```

PHP, on the other hand, forbids this:

```php
function foo()
{
}

function foo()
{
}
```

    Fatal error:  Cannot redeclare foo() (previously declared in F1:L1) in F2 on line L2

