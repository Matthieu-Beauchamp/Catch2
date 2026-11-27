cxx_library(
    name = "catch2",
    header_namespace = "",
    exported_header_style = "system",
    exported_headers = {
        file.removeprefix("src/"): file
        for file in glob(["src/catch2/**/*.hpp"])
    },
    srcs = glob(
        ["src/catch2/**/*.cpp"],
        exclude = ["src/catch2/internal/catch_main.cpp"],
    ),
    visibility = ["PUBLIC"],
)

cxx_library(
    name = "catch2_main",
    srcs = ["src/catch2/internal/catch_main.cpp"],
    exported_deps = [":catch2"],
    visibility = ["PUBLIC"],
)
