
 __midtermpath__list and every<strong>n</strong>th point will be inserted into the list of __waypoints__    1 At ever frame the agent will check points in its __midtermpath__ up to n for line of sight. The agent will assign the __currentLocalTarget__ to the agent and this will be used by that agent as the prefered direction of travel.    1 When an agent reaches a __waypoint__ the first n points in the __midtermapth__ will be removed.        1 In this case location( __waypoint__) == location(<strong>midtermpath</strong>[<strong>n</strong>])       1 This is used as a performance heuristic. It might also be important to the advancement of the agent. The following is a sequence of images that show the effects of the planning method.

* The Blue path is the __midtermapth__
* The white line and grye star show the __currentLocalTarget__
* As can be seen as the agent round the corner the currentLocalTarget extends to __midtermpath[n]__
* The red line shows agent neighbours.



<table>
  <tr>
    <td>
      <img src="http://titan.cse.yorku.ca/twiki/pub/Main/SteerSuitePathPlanning/frame-0.png"/>
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      <img src="http://titan.cse.yorku.ca/twiki/pub/Main/SteerSuitePathPlanning/frame-1.png"/>
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      <img src="http://titan.cse.yorku.ca/twiki/pub/Main/SteerSuitePathPlanning/frame-2.png"/>
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      <img src="http://titan.cse.yorku.ca/twiki/pub/Main/SteerSuitePathPlanning/frame-3.png"/>
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      <img src="http://titan.cse.yorku.ca/twiki/pub/Main/SteerSuitePathPlanning/frame-4.png"/>
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
</table>
This method does cause agents to have to go to specific waypoints ( __midtermpath[n]__, where<strong>n</strong>determines the location).

Note: the blue flag is a waypoint not the agents final goal.

<img src="http://titan.cse.yorku.ca/twiki/pub/Main/SteerSuitePathPlanning/fixedWayPoint.png"/>

-- [[Main.GlenBerseth]] - 2015-02-12


