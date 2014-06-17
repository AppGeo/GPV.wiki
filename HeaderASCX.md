At the top level of the GPV code file structure, there is a file called header.ascx.  This file contains only one line of code:

'''
<%@ Control Language="C#" ClassName="Header" %>
'''

You can add your own HTML to include a logo or links to other web pages, such as the Falmouth search page, shown here:

'''
<div>
  <table id="headerContent" cellpadding="0" cellspacing="0">
    <tr>
      <td align="left">
        <a id="goToLink" href="http://gisdpw/search/search.aspx" target="Search">Return to Search</a>
      </td>
      <td align="left">
      <a href="http://www.falmouthmass.us/"><IMG SRC="images/custom/colorseal.jpg" WIDTH="150" HEIGHT="150" BORDER="0" title="Falmouth Town Seal" ALT="Town of Falmouth"></A>
      </td>
    </tr>
  </table>
  <script type="text/javascript" language="javascript">
    window.name = "GPV";
  </script>
</div>
'''
