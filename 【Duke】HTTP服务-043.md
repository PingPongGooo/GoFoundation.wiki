### Default Router
func (sh serveHandler) ServeHTTP(rw RespomseWriter, req *Request){
    handler := sh.srv.Handler
    if handler == nil{
        handler = DefaultServeMux // 使用缺省的Router
    }
    if req.RequestURI == "*" && req.Method == "OPTIONS" {
         handler = globalOptionsHandler{}
    }
    handler.ServeHTTP(rw, req)
}