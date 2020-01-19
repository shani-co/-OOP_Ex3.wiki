* private void build()-  The main function that create the KML string with all the data. Initializes it on the kml field.

* private String upper()-  The beginning of the KML file (constant).

*  public void placemark(double x, double y, int id)- create a string that represent a 'placemark' Kml code snippet.

*  private String date()-  Method that uses Date class of java to init finalDate, that used while creating placemark.

* private String IconRobots(int id)-Puts a Icon of robot (from google earth's icons).

*  private String IconFruits(int id)- puts icons of Fruits: YELLOW sign for banana GREEN sign for apple.

*  private String IconNodes(int id)-  Add icon of vertex or node: a pink thumbtack.

*  public void toKML_file()- Add the end of the KML file and try to create a string (using BufferWriter).

* 