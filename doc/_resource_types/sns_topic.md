# sns_topic

The `sns_topic` resource allows you to test AWS SNS topics by specifying either the topic ARN or topic name.

## Examples

### Using topic ARN (traditional approach)

```ruby
describe sns_topic('arn:aws:sns:us-east-1:123456789:foobar') do
  it { should exist }
end
```

### Using topic name (new enhanced approach)

```ruby
describe sns_topic('foobar') do
  it { should exist }
end
```

### Common arguments

`topic_arn` is a string of the ARN of the SNS Topic. You can also specify the topic by name, which will be converted to an ARN using the standard format.

`subscribed` is a string of the SNS Topic subscription ARN.