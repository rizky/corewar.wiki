<table>
  <tr><td>live</td><td width="50%" align="center">Live</td><td>0x01</td></tr>
  <tr><td colspan="2">Parameter: S(D4)</td><td>Duration: 10 </td></tr>
  <tr><td>OCP: No</td><td>% IDX_MOD: No</td><td>Modify Carry: No</td></tr>
  <tr><td colspan="3">tl;dr: This operation tells vm that a process and certain champion are still alive!</td></tr>
  <tr><td colspan="3">Live operation reports that the player is alive. 1st param is the player id. live takes the 1st param which is -1 and report it as alive. -1 is the id of the first player thus it will report player 1 as alive Report the player as alive 1st Param is the player id. The value of the 1st param is an integer. The vm report player 1 as alive once. live takes the 1st param which is -2 and report it as alive. -2 is the id of the second player thus it will report player 2 as alive The vm report player 2 as alive twice and non for player 1 Because “tester” live %-2 report player 2 as alive and “zork” do live on itself so it will report itself as alive</td></tr>
</table>

---

<table>
  <tr><td>ld</td><td width="50%" align="center">Load</td><td>0x02</td></tr>
  <tr><td colspan="2">Parameter: S (ID | D4), D (RG)</td><td>Duration: 5 </td></tr>
  <tr><td>OCP: Yes</td><td>% IDX_MOD: Yes</td><td>Modify Carry: Yes</td></tr>
  <tr><td colspan="3">tl;dr: This operation load value to a register!</td></tr>
  <tr><td colspan="3">If S = ID,  Save the memory from RAM into REGISTER specified in 2nd param. if S = D4, Save the value as it is (as a number if you don’t understand what i mean) into REGISTER specified in 2nd param.</td></tr>
</table>