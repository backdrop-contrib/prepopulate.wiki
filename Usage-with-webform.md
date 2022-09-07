@yorkshirepudding [writes](https://github.com/backdrop-contrib/prepopulate/issues/2#issuecomment-1236671885):

> Ok after looking at [this drupal issue](https://www.drupal.org/project/prepopulate/issues/1772148)

> I tried `/form/398/contact?edit[submitted][who_is_your_message_for][2]=2`

> and this worked.

> For reference, the `[submitted]` bit is from the name attribute of each of the radio buttons in the group:

> `name="submitted[who_is_your_message_for]"`

> but it has to go into square brackets. `[2]` and `=2` refer to the value attribute of the individual radio button:

> `value="2"`
