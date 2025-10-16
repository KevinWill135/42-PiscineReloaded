SRCS = ./srcs/
INCLUDES = ./includes
OBJS = $(SRCS)ft_putchar.o $(SRCS)ft_putstr.o $(SRCS)ft_strcmp.o $(SRCS)ft_strlen.o $(SRCS)ft_swap.o
CFLAGS = -Wall -Wextra -Werror -I $(INCLUDES)
NAME = libft.a

all: $(NAME)

$(NAME): $(OBJS)
	ar rcs $@ $(OBJS)
	ranlib $(NAME)

$(SRCS)%.o: $(SRCS)%.c
	cc $(CFLAGS) -c $< -o $@

clean:
	rm -f $(OBJS)

fclean: clean
	rm -f $(NAME)

re: fclean all