1) Server return an index.html file to a client
2) BibaViewEngine.Start(mainTagName) creates an instance of an BibaViewEngine class
3) BVE makes a request to "app/start"
4) Server compiles an entry component end responds
5) Client take a responded compiled component and pastes html to an element specified as main
6) Controller marked with "*" will activate if exists
7) BibaRouter instanciates on a client side and try to make a request to a server by a current location
8) If route exists server will compile component and responds if not BVE ends job
9) Client takes responded component and will try to paste it to a "router-container' element if exists
10) Controller with current route mark will activate if exists

On click on "router-path" element BVE will do 8 to 10 steps