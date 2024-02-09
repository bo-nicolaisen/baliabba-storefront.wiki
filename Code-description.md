# Landing page
## createLoadingScreen
    Dependencies:  domelement id to build in, loading graphics url. css class names "LoadingScreen" to add to build id
    Create dom element for graphics
    create dom element for text.

## GetCategoryData
    Dependencies: API url.
    send request to api url
    when recieved data, convert data to readable format
    send data to reciveCategoryData

## reciveCategoryData
    Dependencies: data
    * is data as expected
    * send data to BuildNavBar
    * else
    * end data to errorSystem

## errorSystem
    Dependencies: data text
    Log text to console as error
    call BuildErrorMessage

## BuildErrorMessage
    Create a section with the text "sorry something went wrong"
    Create button with text "get back to safty" with link to landing page


