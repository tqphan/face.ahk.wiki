For this basic example, we will create a binding that presses space key when eyebrows are raised. To detect when eyebrows raise, we will use the blendshape named "browInnerUp". 

Open the Blendshapes window and inspect the value of "browInnerUp". Here is a screen recording of the Blendshapes when I raised my eyebrows. Noticed that the value of "browInnerUp" goes from 0 to 70 when I raised my eyebrows.

<img src="https://tqphan.github.io/img/ui-blendshapes.gif">

In the "Start" sub-section, we can enter the following information in the text fields:

* Javascript Expression: `browInnerUp > 50`
* SendInput Expression: `{space}`
* Debounce: 0

Your binding should look like this.

<img src="https://tqphan.github.io/img/ui-example-basic.jpeg">

Whenever `browInnerUp` is above 50, the space key will be pressed. Keep in mind that the value used in the `browInnerUp` comparison is different for each user. Be sure to check with the Blendshapes values to determine a value that works best for you.