For this basic example, we will create a binding that presses space key when eyebrows are raised. To detect when eyebrows raise, we will use the blendshape named "browInnerUp". 

Open the Blendshapes window and inspect the value of "browInnerUp". Here is a screen recording of the Blendshapes when I raised my eyebrows. Noticed that the value of "browInnerUp" goes from 0 to 70 when I raised my eyebrows.


<center>
<table width="100%">
    <tr>
      <th width="1000px">_neutral</th>
      <th width="1000px">browInnerUp</th>
    </tr>
  <tr>
    <td align="center"><img src="https://tqphan.github.io/img/bs/blendshape00000.jpg"></td>
    <td align="center"><img src="https://tqphan.github.io/img/bs/blendshape00003.jpg"></td>
  </tr>
  <tr colspan="2">
    <td align="center" colspan="2"><img src="https://tqphan.github.io/img/ui-example-basic-bs.gif"></td>
  </tr>
</table>
</center>
In the "Start" sub-section, we can enter the following information in the text fields:

* Javascript Expression: `browInnerUp > 50`
* SendInput Expression: `{space}`
* Debounce: 0

Your binding should look like this.

<img src="https://tqphan.github.io/img/ui-example-basic.jpeg">

Whenever `browInnerUp` is above 50, the space key will be pressed. Keep in mind that the value used in the `browInnerUp` comparison is different for each user. Be sure to check with the Blendshapes values to determine a value that works best for you.

Face.ahk processes each frame received from the live camera feed. For every frame, the Javascript Expression is evaluated. When the Javascript Expression is evaluated to true, the SendInput Expression would be executed. Use the Debounce slider to set the amount of time (in milliseconds) that `browInnerUp` must be held before the SendInput Expression is executed.