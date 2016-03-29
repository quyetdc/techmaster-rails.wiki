### Validations

* Uniqueness with scope
For example, I have two models, that is book and collection. I create a ```n-n``` association between them. But I wanna validate that we can add a book to a collection only one time. We can use uniqueness validation with scope
Like this
```
  validates :book_id, uniqueness: {
                        scope: :collection_id,
                        message: 'We should not add a book to a collection two times'
                      }
```