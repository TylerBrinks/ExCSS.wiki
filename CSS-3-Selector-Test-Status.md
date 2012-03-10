CSS Level 3 Selector Unit Test Status

<table>
  <tbody>
  <tr>
    <th>Selector</th>
    <th>Status</th>
  </tr>
  <tr>
    <td>*</td>
   <td><img src="http://i.imgur.com/SAxXM.png"/></td>
   </tr>
  <tr>
    <td>E</td>
   <td><img src="http://i.imgur.com/SAxXM.png"/></td>
   </tr>
  <tr>
    <td>E[foo]</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E[foo="bar"]</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E[foo~="bar"]</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E[foo^="bar"]</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E[foo$="bar"]</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E[hreflang|="en"]</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:root</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:nth-child(n)</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:nth-last-child(n)</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:nth-of-type(n)</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:nth-last-of-type(n)</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:first-child</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:last-child</td>
   <td><img src="http://i.imgur.com/SAxXM.png"/></td>
   </tr>
  <tr>
    <td>E:first-of-type</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:last-of-type</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:only-child</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
</tr>
  <tr>
    <td>E:only-of-type</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:empty</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:link <br>E:visited</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:active <br>E:hover <br>E:focus</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:target</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:lang(fr)</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:enabled<br>E:disabled&nbsp;</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:checked<br>E:indeterminate&nbsp;</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:contains("foo")</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E::first-line</td>
   <td><img src="http://i.imgur.com/SAxXM.png"/></td>
   </tr>
  <tr>
    <td>E::first-letter</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E::selection</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E::before</td>
   <td><img src="http://i.imgur.com/SAxXM.png"/></td>
   </tr>
  <tr>
    <td>E::after</td>
   <td><img src="http://i.imgur.com/SAxXM.png"/></td>
   </tr>
  <tr>
    <td>E.warning</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E#myid</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E:not(s)</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E F</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E &gt; F</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E + F</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr>
  <tr>
    <td>E ~ F</td>
    <td><img src="http://i.imgur.com/SAxXM.png"/></td>
	</tr></tbody></table>

*Passed* ![Passed](http://i.imgur.com/SAxXM.png)

*Failed* ![failed](http://i.imgur.com/zebvb.png)