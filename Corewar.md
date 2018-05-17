Corewar, a programming game in which two or more battle programs compete for control of a virtual computer. These battle programs are written in an abstract assembly language

<table>
  <tr><td>Live</td><td width="50%" align="center">Live</td><td>0x01</td></tr>
  <tr><td colspan="2">Usage: live S(D4)</td><td>Duration: 10 </td></tr>
  <tr><td>OCP: No</td><td>% IDX_MOD: No</td><td>Modify Carry: No</td></tr>
  <tr><td colspan="3">Live operation reports that the player is alive. 1st param is the player id. live takes the 1st param which is -1 and report it as alive. -1 is the id of the first player thus it will report player 1 as alive Report the player as alive 1st Param is the player id. The value of the 1st param is an integer. The vm report player 1 as alive once. If still cannot understand it, to be simple : this operation is crucial to survive! live takes the 1st param which is -2 and report it as alive. -2 is the id of the second player thus it will report player 2 as alive The vm report player 2 as alive twice and non for player 1 Because “tester” live %-2 report player 2 as alive and “zork” do live on itself so it will report itself as alive</td></tr>
</table>