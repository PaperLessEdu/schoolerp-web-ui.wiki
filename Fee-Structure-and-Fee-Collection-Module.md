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
    <td>gender</td>
    <td>Male / Female</td>
  </tr>
  <tr>
    <td>totalFee</td>
    <td>Total fee for that Standard</td>
  </tr>
</table>
</body>
</html>

### Fee Installments

Table Name: fee_installment
<html>
<body>
<table>
  <tr>
    <th>Field</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>fee_installment_id</td>
    <td>Primary key</td>
  </tr>
  <tr>
    <td>fee_master_id</td>
    <td>Foreign key of Fee Master table</td>
  </tr>
  <tr>
    <td>type</td>
    <td>Type can be Installment / OneTime </td>
  </tr>
  <tr>
    <td>amount</td>
    <td>Amount of the installments</td>
  </tr>
  <tr>
    <td>payableDate</td>
    <td></td>
  </tr>
</table>
</body>
</html>

### Fee Installments Breakdown
Table Name: fee_installments_breakdown
<html>
<body>
<table>
  <tr>
    <th>Field</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>fee_installment_breakdown_id</td>
    <td>Primary key</td>
  </tr>
  <tr>
    <td>fee_installment_id</td>
    <td>Foreign key of Fee Installment table</td>
  </tr>
  <tr>
    <td>name</td>
    <td></td>
  </tr>
  <tr>
    <td>amount</td>
    <td></td>
  </tr>
</table>
</body>
</html>

## Fee Collection Details
### Fee Collection
Table Name: fee_collection

<html>
<body>
<table>
  <tr>
    <th>Field</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>fee_collection_id</td>
    <td>Primary key</td>
  </tr>
  <tr>
    <td>student_id</td>
    <td>Foreign key of Student table</td>
  </tr>
  <tr>
    <td>fee_installments_id</td>
    <td>Foreign key of Fee Installment table</td>
  </tr>
  <tr>
    <td>amount</td>
    <td>Collected Amount</td>
  </tr>
  <tr>
    <td>collectionDate</td>
    <td>Date on which Fee has collected</td>
  </tr>
  <tr>
    <td>collectionType</td>
    <td>Collection type can be Cash / Check / OnlinePayment</td>
  </tr>
  <tr>
    <td>comment</td>
    <td>In comment admin can mention check number, Bank Name, Online Payment Reference etc.</td>
  </tr>
</table>
</body>
</html>