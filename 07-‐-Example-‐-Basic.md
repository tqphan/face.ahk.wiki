For this example, we will create a binding that presses and immediately releases the `Space` key when the eyebrows are raised. To detect eyebrows raise, we will use the blendshape named `browInnerUp`. 

<table width="100%">
    <tr>
      <th width="1000px">_neutral</th>
      <th width="1000px">browInnerUp</th>
    </tr>
  <tr colspan="2">
    <td align="center" colspan="2"><img src="https://tqphan.github.io/img/ui-example-basic-bs.gif"></td>
  </tr>
  <tr>
    <td align="center"><img src="https://tqphan.github.io/img/bs/blendshape00000.jpg"></td>
    <td align="center"><img src="https://tqphan.github.io/img/bs/blendshape00003.jpg"></td>
  </tr>
</table>

In the "Start" sub-section of the Binding, enter the following information in the text fields:

* Javascript Expression: `browInnerUp > 50`
* SendInput Expression: `{space}`
* Debounce: 0

The Binding UI should look like this.

<img src="https://tqphan.github.io/img/ui-example-basic.jpeg">



Whenever `browInnerUp` is above 50, the `Space` key will be pressed and immediately released. Keep in mind that the value used in the `browInnerUp` comparison is different for each user. Be sure to check with the Blendshapes values to determine a value that works best for you.

Face.ahk processes each frame from the live camera feed. For every frame, the `Javascript Expression` is evaluated. When the `Javascript Expression` is evaluated to `true`, the content in the `SendInput Expression` is sent to AutoHotKey's SendInput function to be processed. For more information on AutoHotKey's SendInput function, please refer to [AutoHotKey documentation](https://www.autohotkey.com/docs/v2/lib/Send.htm#SendInputDetail). Use the Debounce slider to set the amount of time (in milliseconds) that `browInnerUp` must be evaluated to `true` before the SendInput Expression is executed.