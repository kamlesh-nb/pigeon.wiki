Following sample Makefile can be used to build the pigeon app.

```make
PROJECT = ./service/bin/app_name

CPP = $(wildcard ./service/source/*.cpp)

INC = -I ./service/include/ \
      -I /usr/local/include/pigeon \
      -I /usr/local/include/rdb

LIBS = 	pthread pigeon \
	uv z http_parser  

LIBD = -L /usr/lib -L /usr/local/lib/pigeon -L /usr/local/lib

CXX = clang++

FLAGS = -Wall -std=c++14 -O3 $(INC)

OBJ = $(CPP:.cpp=.o)

%.o: %.cpp
	$(CXX) $(FLAGS) -c $^ -o $@

all:	build clean

build: $(OBJ)
	$(CXX) $(FLAGS) $(OBJ) -o $(PROJECT) $(LIBD) $(addprefix -l, $(LIBS))

clean:
	rm ./service/source/*.o

```