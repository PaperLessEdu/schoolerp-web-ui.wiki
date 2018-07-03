Ref: [Orbis School Fee Structure](https://www.theorbisschool.com/keshavnagar/images/Fee_Structure/TOS1_P_FEE_2017-18-19.pdf)
## Fee Structure Details
### Fee Master
Table Name: fee_master
<html>
<body>
<table>
  <tr>
    <th>Field</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>fee_master_id</td>
    <td>Primary key</td>
  </tr>
  <tr>
    <td>standard_id</td>
    <td>Foreign key of standard table</td>
  </tr>
  <tr>
    <td>Total Fee</td>
    <td></td>
  </tr>
</table>
</body>
</html>

### Fee Installments
Table Name: fee_installments
<html>
<body>
<table>
  <tr>
    <th>Field</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>fee_installments_id</td>
    <td>Primary key</td>
  </tr>
  <tr>
    <td>fee_master_id</td>
    <td>Foreign key of Fee Master table</td>
  </tr>
  <tr>
    <td>type</td>
    <td>Type can be Quarterly / One Time </td>
  </tr>
  <tr>
    <td>Amount</td>
    <td></td>
  </tr>
  <tr>
    <td>Payable Date</td>
    <td></td>
  </tr>
</table>
</body>
</html>


## Fee Collection Details
