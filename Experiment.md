```cpp 
const ot::objdef_params& get_objdef_params() const 
```

  <table>
   <tr>
<td colspan="3">
 <pre lang="cpp"><code>const ot::objdef_params& get_objdef_params() const</code></pre>
 </td>
</tr>
    <tr> 
       <th width="500"> Parameter Description </th> 
       <th width="500"> Returns </th> 
       <th width="500"> Description </th>
    </tr>
    <tr> 
      <td> </td>
      <td><strong> return: </strong> objdef parameters </td> 
      <td> Get the objdef parameters associated with the vehicle </td>
    </tr> 
  </table> 


```cpp
bool resolve_path(ot::path_rel_to ref, const coid::token& path, ifc_out coid::charstr& dst) const
```

  <table> 
    <tr> 
       <th width="500"> Parameter Description </th> 
       <th width="500"> Returns </th> 
       <th width="500"> Description </th>
    </tr>
    <tr> 
      <td> <strong> ref </strong> - The reference path<br><strong> path </strong> - The relative path<br><strong> dst </strong> - The resolved path </td>
      <td><strong> return: </strong> false on argument error </td> 
      <td> Resolve relative path </td>
    </tr> 
  </table> 


***