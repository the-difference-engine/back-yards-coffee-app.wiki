### My Recommendations
  - Change carted_products table (or just delete and create new table if that is easier)
    - change table name to carts
    - remove product_id, quantity, grind_id, sku, name, price
    - add order_id field
    - has_one :order in model
    - has_many :line_items
    - has_many :products, through: line_items

  - Create line_items table (the alternative of which is has_and_belongs_to_many between carts and products, I prefer a new table)
    - fields:
      - cart_id
      - product_id
      - quantity
    - belongs_to :cart

  - Change products table
    - add type field (subscription or one-time-buy)
    - add interval field
    - basically make one item for every combination of subscription type and product name (not the best data modeling, but it is quick and dirty)
    - example field:
      - name: 'Blend of Blends'
      - description: 'whatever'
      - type: 'subscription'
      - interval: 'weekly'

### Next Steps
  - Once we do this, pretty much everything will break on the site
  - Once we finish this the code will be immaculate though, easy to extend and such
  - To avoid conflicts, perhaps two of you should pair to get these migrations out of the way and merged.
  - Once merged, divide and conquer. One person take one view and someone else another
