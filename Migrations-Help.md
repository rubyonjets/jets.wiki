## Migration Example

```ruby
class PostsMigration < DynamodbModel::Migration
  def up
    create_table :posts do |t|
      t.partition_key "id" # required
      t.provisioned_throughput(5) # sets both read and write, defaults to 5 when not set

      # Instead of using partition_key and sort_key you can set the
      # key schema directly also
      # t.key_schema([
      #     {attribute_name: "id", :key_type=>"HASH"},
      #     {attribute_name: "created_at", :key_type=>"RANGE"}
      #   ])
      # t.attribute_definitions([
      #   {attribute_name: "id", attribute_type: "N"},
      #   {attribute_name: "created_at", attribute_type: "S"}
      # ])

      # other ways to set provisioned_throughput
      # t.provisioned_throughput(:read, 10)
      # t.provisioned_throughput(:write, 10)
      # t.provisioned_throughput(
      #   read_capacity_units: 5,
      #   write_capacity_units: 5
      # )
    end
  end
end
```

Table name with be namespaced based on a `table_namespace`.  This can be configured in
`config/dynamodb.yml`:

```yaml
development:
  table_namespace: "mynamespace"
```

This results in:

```ruby
create_table "posts" => table_name: "mynamespace-posts"
```

In Jets project you can set the namespace based on
`Jets.config.table_namespace`, which is based on the project name and
a short environment name.  Example:

`config/dynamodb.yml`:

```yaml
development:
  table_namespace: <%= Jets.config.table_namespace %>
```

If your project_name is proj and environment is production, then 

```
create_table "posts" => table_name: "proj-prod-posts"
```

If your project_name is proj and environment is staging:

```
create_table "posts" => table name: "proj-stag-posts"
```

If your project_name is proj and environment is development:

```
create_table "posts" => table name: "proj-dev-posts"
```

If the table_namespace is set to a blank string or nil, then a namespace
will not be prepended at all.

```yaml
development:
  table_namespace: nil
```

```
create_table "posts" => table name: "posts"
```

You can also set the `table_namespace` and `table_name` in the model itself.

```ruby
class Post < DynamodbModel::Item
  table_namespace nil
  table_name "post_items"
end
```