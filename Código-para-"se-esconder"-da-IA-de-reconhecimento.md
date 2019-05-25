Pesquisadores de uma universidade na Bélgica desenvolveram um meio de "enganar" os sistemas de vídeo de IA através de uma imagem com cores definidas. A imagem ainda não é capaz de esconder pessoas de todos detectores, e foi demonstrada em um sistema open-source de reconhecimento chamado YOLO (You Only Look Once). Entretanto,uma brecha nesse projeto é que o treinamento das redes neurais convolucionais, se alimentado com essas imagens de confusão, poderá reconhecê-las.

* YOLO: detecção de objetos em tempo real (estratégia de apenas uma etapa, porém não possui tanta acurácia) com Open CV.
"O que?" e "Onde?"

![](https://www.pyimagesearch.com/wp-content/uploads/2018/11/yolo_design.jpg)

O algoritmo trata a detecção de objetos como um problema de regressão, então pega a imagem dada e simultaneamente identifica suas coordenadas e seu rótulo correspondente de possibilidades.
Suas desvantagens são: nem sempre detecta objetos pequenos nem grupos de objetos agrupados.

> https://www.pyimagesearch.com/2018/11/12/yolo-object-detection-with-opencv/
> https://pjreddie.com/darknet/yolov2/

